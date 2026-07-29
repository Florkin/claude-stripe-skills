# Event types map — which events matter for which flow

Pinned API version: `2026-06-24.dahlia`. Event names below are confirmed exact names. Subscribe to the
**minimum** set your flow needs (fewer events = less noise, less to dedupe). Each group cross-links the
sibling skill that owns the flow.

General rules that apply to every group:
- Handlers must **not assume ordering** — re-fetch related objects rather than trusting arrival order.
- Dedupe on `event.id`; ack 2xx fast; verify the signature first. (See ../SKILL.md + sibling reference
  files.)

## payment_intent.* — one-time payments → **stripe-suite:payments**

| Event | Meaning / when to act |
|---|---|
| `payment_intent.created` | New PaymentIntent created. |
| `payment_intent.processing` | Payment started processing (common for async/delayed methods). |
| `payment_intent.requires_action` | Customer action needed (e.g. 3DS challenge). |
| `payment_intent.amount_capturable_updated` | Funds authorized and available to capture (manual capture). |
| `payment_intent.partially_funded` | `customer_balance` PI `amount_remaining` changed. |
| `payment_intent.succeeded` | **Payment completed — fulfill here.** |
| `payment_intent.payment_failed` | Attempt to create a PM or charge failed. |
| `payment_intent.canceled` | PI canceled. |

Minimal set for a card checkout: `payment_intent.succeeded` + `payment_intent.payment_failed`.

## checkout.session.* — Stripe Checkout / Payment Links → **stripe-suite:payments / stripe-suite:billing**

| Event | Meaning / when to act |
|---|---|
| `checkout.session.completed` | Session completed successfully — **primary fulfillment signal** for Checkout. For async payment methods this means "submitted", not necessarily "paid". |
| `checkout.session.async_payment_succeeded` | A delayed payment method later succeeded — fulfill now. |
| `checkout.session.async_payment_failed` | A delayed payment method later failed. |
| `checkout.session.expired` | Session expired without completion. |

For delayed/async payment methods, listen to all four; `completed` alone is not final. Subscription-mode
Checkout also drives `customer.subscription.*` and `invoice.*` — see stripe-suite:billing.

## invoice.* — invoicing & subscription billing → **stripe-suite:billing**

Full confirmed set: `invoice.created`, `invoice.finalized`, `invoice.finalization_failed`,
`invoice.sent`, `invoice.upcoming`, `invoice.will_be_due`, `invoice.overdue`, `invoice.updated`,
`invoice.paid`, `invoice.overpaid`, `invoice.payment_action_required`,
`invoice.payment_attempt_required`, `invoice.payment_failed`, `invoice.payment_succeeded`,
`invoice.marked_uncollectible`, `invoice.voided`, `invoice.deleted`.

Key ones:

| Event | Meaning / when to act |
|---|---|
| `invoice.paid` | **Grant/extend product access here** (money actually collected). |
| `invoice.finalized` | Invoice is ready to be paid — **not yet paid**. Do not grant access on this. |
| `invoice.finalization_failed` | Could not finalize — inspect `last_finalization_error`; with Stripe Tax check `automatic_tax.status`. Silent revenue-leak risk (see reconciliation reference). |
| `invoice.payment_failed` | Payment attempt failed — dunning/retry territory. |
| `invoice.payment_action_required` | Customer must act (e.g. 3DS) to complete payment. |
| `invoice.upcoming` / `invoice.will_be_due` / `invoice.overdue` | Lifecycle reminders for pre-billing prep, due-soon, and past-due handling. |

Note: both `invoice.paid` and `invoice.payment_succeeded` exist in the API reference; subscriptions docs
emphasize **`invoice.paid`** — prefer it for the access-grant trigger.

⚠️ `invoice.created` 72-hour rule: not returning 200 within 72h delays invoice finalization
account-wide (compounds across all endpoints). See ../SKILL.md gotchas.

## customer.subscription.* — recurring lifecycle → **stripe-suite:billing**

| Event | Meaning / when to act |
|---|---|
| `customer.subscription.created` | Subscription started. |
| `customer.subscription.updated` | Something changed — **fires for many distinct causes** (renewal, discount added, line item added, plan change). Diff `data.previous_attributes` / inspect actual changed fields; don't assume one cause. |
| `customer.subscription.deleted` | Subscription ended — **revoke access**. |
| `customer.subscription.paused` / `.resumed` | Subscription paused / resumed. |
| `customer.subscription.trial_will_end` | Fires ~3 days before trial end — verify a payment method exists. |
| `customer.subscription.pending_update_applied` / `.pending_update_expired` | A pending update (e.g. awaiting payment confirmation) was applied / expired. |

## terminal.reader.* — in-person / POS → **stripe-suite:terminal**

Only three confirmed events (action lifecycle; no payment-specific reader events surfaced):
`terminal.reader.action_succeeded`, `terminal.reader.action_failed`, `terminal.reader.action_updated`.

Note: some Terminal/Issuing authorization flows require a **synchronous** response and cannot be routed
to organization-level destinations — use an account-scoped endpoint. (See ../SKILL.md delivery semantics.)

## account.* — Connect platforms → **stripe-suite:connect**

| Event | Meaning / when to act |
|---|---|
| `account.updated` | A connected account's status/property changed — track KYC / capability / `requirements` changes. |
| `account.application.authorized` | A connected account connected to your platform. |
| `account.application.deauthorized` | A connected account disconnected — revoke local API access / cleanup. |
| `account.external_account.created` / `.updated` / `.deleted` | Bank account / card added, changed, or removed — update payout routing. |

Related but outside the `account.*` namespace: `person.updated` (KYC person object changes);
`capability.updated` (exists, but exact payload shape **UNVERIFIED** — confirm before relying on
specific fields).

**Connect event scoping (important):**
- Configure "Events from" = **Your account** vs **Connected accounts** (Dashboard), or
  `connect=false` / `connect=true` via API/CLI.
- Connected-account events carry a top-level `account` field with the connected account id.
- Gotcha: **v2** Account-object events triggered by a connected account are scoped under **Your
  account**, even though **v1**-style events from the same connected account are scoped under
  **Connected accounts** — same underlying account, different event-API generation, different scope
  bucket. See stripe-suite:connect.
- CLI testing: `stripe listen --forward-connect-to <url>` +
  `stripe trigger --stripe-account <acct_id> account.updated` for connected-account scope, vs plain
  `stripe listen --forward-to <url>` + `stripe trigger account.updated` for platform scope.

---

## Thin vs snapshot ("instant") events

Chosen once per event destination via `event_payload: "snapshot" | "thin"` (see ../SKILL.md §1).
**Verified** against `docs.stripe.com/api/v2/core/event_destinations/create`: `event_payload` is a
**required** enum on `POST /v2/core/event_destinations` — `thin` (events from v2 APIs) or `snapshot`
(events from v1 APIs) — alongside required `name`, `enabled_events`, `type`
(`webhook_endpoint` | `amazon_eventbridge` | `azure_event_grid`). When `event_payload=snapshot`, the
optional **`snapshot_api_version`** pins the API version those events are rendered as.

**Snapshot / instant (classic v1 style)** — full self-contained payload. `data.object` holds the
complete resource state at event time, plus `data.previous_attributes` on updates. This is what
virtually all v1 resource events use: `payment_intent.*`, `invoice.*`, `customer.subscription.*`,
`checkout.session.*`, `account.*`, `terminal.reader.*`. You can act directly on the payload (though
re-fetching is still recommended for consequential state — payload may be stale/out-of-order).

**Thin (v2, newer v2-native resources, e.g. `v1.billing.meter.error_report_triggered`)** — a
lightweight notification: `type` + a `related_object` reference (id + minimal info), **no embedded
snapshot**, and the payload is **unversioned**. You MUST call back into the API to get state:
- `fetch_related_object()` — current live state of the affected resource, or
- `fetch_event()` — the full versioned Event object (honoring your pinned `Stripe-Version`).

Cross-SDK caveat: the thin-event helpers were confirmed on the fetched docs **only for Python** —
stripe-python `client.parse_event_notification(body, sig_header, secret)` returns a notification object
exposing `.type`, `.related_object`, `.fetch_related_object()`, `.fetch_event()`. Conceptually
equivalent helpers exist per SDK, but the exact **method names for Ruby / Node / PHP are UNVERIFIED** —
confirm against each SDK's docs before writing them.

Migration snapshot → thin: `docs.stripe.com/webhooks/migrate-snapshot-to-thin-events` exists; only its
existence/direction is confirmed. **Exact migration steps/breaking changes are UNVERIFIED** — do not
fabricate them; consult the page directly.

CLI: snapshot via `stripe listen --forward-to <url>`; thin via
`stripe listen --forward-thin-to <url> --thin-events "*"`. See testing-with-cli.md.

## Sources

- https://docs.stripe.com/api/events/types
- https://docs.stripe.com/webhooks
- https://docs.stripe.com/billing/subscriptions/webhooks
- https://docs.stripe.com/connect/webhooks
- https://docs.stripe.com/event-destinations
- https://docs.stripe.com/webhooks/migrate-snapshot-to-thin-events (title/existence only, not fetched)
- https://docs.stripe.com/api/v2/core/event_destinations/create (event_payload enum, snapshot_api_version)
