---
name: webhooks
description: >-
  Use when receiving, verifying, or acting on Stripe events server-side — building a webhook endpoint,
  verifying the Stripe-Signature header, handling event delivery/retries/duplicates, or deciding which
  events matter for a payment / subscription / checkout / Terminal / Connect flow. This skill is the
  shared foundation referenced by ALL other stripe-* skills (stripe-suite:payments, stripe-checkout,
  stripe-suite:billing, stripe-suite:terminal, stripe-suite:connect). Triggers — "webhook", "Stripe-Signature",
  "whsec_", "constructEvent / construct_event", "signature verification failed", "No signatures found
  matching", "event destination", "thin vs snapshot event", "payment_intent.succeeded /
  checkout.session.completed / invoice.paid / customer.subscription.updated / account.updated",
  "stripe listen", "stripe trigger", "resend event", "duplicate webhook / idempotent processing",
  "raw body / body-parser broke my webhook", "which events should I listen to". API version pinned
  2026-06-24.dahlia.
model: sonnet
---

# Stripe Webhooks

Server-side ingestion of Stripe events. A webhook endpoint is Stripe's way of pushing you asynchronous
notifications ("this payment succeeded", "this subscription renewed") so you don't have to poll.

**Pinned API version: `2026-06-24.dahlia`.** A webhook endpoint carries its *own* API-version pin, set
at creation time, which controls the shape of the `Event` object it delivers — this is independent of
your SDK/account pin. Verify the endpoint's pinned version matches what your handler expects.

> This is a **shared foundation** skill. If you're implementing a specific product flow, start from its
> skill (`stripe-suite:payments`, `stripe-checkout`, `stripe-suite:billing`, `stripe-suite:terminal`, `stripe-suite:connect`)
> and come here for the endpoint + verification mechanics. The `stripe-suite:integration` router picks the
> right one. Never re-derive auth/idempotency/money rules — those live in the shared foundations.

## When to use / decision tree

```
Do you need to REACT to something that happened in Stripe (payment cleared, subscription renewed,
account updated) rather than something a user just did in a request you control?
  → yes: you need a webhook. Continue.
  → no (you got a synchronous API response you can trust): you may NOT need a webhook at all.

Is the payment method delayed/async (bank debit, some wallets, delayed Checkout)?
  → yes: the synchronous response is NOT final. You MUST use webhooks to learn the outcome.

Is this a subscription / recurring / invoicing integration?
  → yes: webhooks are mandatory (renewals happen with no request from you). See stripe-suite:billing.

Building the endpoint itself?
  → follow "Canonical flow" below. The one non-negotiable: verify signature → ack 200 fast →
    process idempotently in the background.

Which events do I subscribe to?
  → see reference/event-types-map.md (grouped by product, cross-linked to sibling skills).
```

## Canonical flow — the secure endpoint

The endpoint has three responsibilities in strict order. Getting the order wrong is the source of
nearly every webhook bug.

**1. Create the endpoint (one-time setup, not app runtime code).**

Dashboard: Workbench → Webhooks (`dashboard.stripe.com/webhooks`) → "Create an event destination" →
pick scope (Your account vs Connected accounts) → pick the API version for the Event object → select
event types → destination type `webhook_endpoint` → enter HTTPS URL.

API (v2 Event Destinations — the current documented path):

```bash
curl -X POST https://api.stripe.com/v2/core/event_destinations \
  -H "Authorization: Bearer <secret_or_restricted_key>" \
  -H "Stripe-Version: 2026-06-24.dahlia" \
  --json '{
    "name": "My event destination",
    "type": "webhook_endpoint",
    "event_payload": "snapshot",
    "enabled_events": ["payment_intent.succeeded", "payment_intent.payment_failed"],
    "webhook_endpoint": { "url": "https://example.com/webhooks/stripe" }
  }'
```

- `event_payload`: `"snapshot"` (full self-contained payload — what almost every v1 resource event uses)
  or `"thin"` (lightweight notification requiring a callback fetch — v2-native resources). Chosen once
  per destination. See reference/event-types-map.md §"Thin vs snapshot".
- Limits: HTTPS required in production; **max 16 event destinations per account**.
- Requirements: publicly reachable, accepts POST.
- Note: the classic v1 `/v1/webhook_endpoints` REST resource still exists; docs present v2
  `event_destinations` as the canonical flow. Whether v1 creation is deprecated vs legacy-but-supported
  is not explicitly stated — treat v2 as the path forward but don't assume v1 is removed. *(UNVERIFIED
  nuance.)*
- Endpoint creation is a setup task — document as curl/Dashboard, not per-SDK application code.

**2. Verify the signature — reject anything that doesn't match.**

Every delivery carries a `Stripe-Signature` header. You MUST verify it against your endpoint's signing
secret (`whsec_...`) before trusting a single byte of the body. This proves the request came from
Stripe and wasn't replayed.

```
# SDK helper (do this — do not hand-roll HMAC unless you have no SDK):
constructEvent(rawRequestBody, stripeSignatureHeader, endpointSecret[, tolerance])
```

- **`rawRequestBody` must be the raw, unmodified bytes exactly as received** — not re-serialized JSON.
  A global JSON body-parser that runs before your webhook route is the #2 cause of failures.
- On success you get back a verified `Event` object. On failure the SDK throws — return HTTP 400 and
  stop.
- Cross-SDK: stripe-node `stripe.webhooks.constructEvent(body, sig, secret)`; stripe-python
  `stripe.Webhook.construct_event(payload, sig_header, secret)`; stripe-php
  `\Stripe\Webhook::constructEvent($payload, $sig_header, $secret)`; stripe-ruby
  `Stripe::Webhook.construct_event(payload, sig_header, secret)`; raw REST → manual HMAC-SHA256 (see
  reference/signature-verification.md).

Full algorithm, replay tolerance, and the raw-body framework gotchas are in
**reference/signature-verification.md** — read it before shipping.

**3. Acknowledge fast (2xx), then process idempotently in the background.**

```
verify signature
  → return 2xx to Stripe IMMEDIATELY (before doing the real work)
  → hand off to a background job/queue keyed on event.id
        → look up event.id in a "processed events" store; if seen, stop (dedupe)
        → otherwise run business logic, then persist event.id atomically with the side effects
```

- Stripe treats a non-2xx or slow response as a **delivery failure and retries** — a slow synchronous
  handler causes duplicate deliveries and timeout-driven retries. Ack first, work after.
- Duplicates WILL happen (retries, manual resend). Dedupe on `event.id`. See
  reference/reconciliation-and-idempotency.md.
- Webhooks are a *trigger*, not the source of truth. For consequential state (grant access, ship goods)
  re-fetch the authoritative object via the API — mandatory for thin events, recommended for
  out-of-order snapshot events.

## Key objects & fields

**`Event` (snapshot / v1 style)** — the object `constructEvent` returns:

| Field | Meaning |
|---|---|
| `id` (`evt_...`) | Unique event id — **your dedupe key**. |
| `type` | e.g. `payment_intent.succeeded`. Branch handler logic on this. |
| `data.object` | Full resource snapshot **at event time** (may be stale by the time you read it). |
| `data.previous_attributes` | On `*.updated` events: only the fields that changed (their prior values). |
| `created` | Unix timestamp. |
| `livemode` | `true`/`false` — distinguish live vs test traffic on a shared endpoint. |
| `pending_webhooks` | Count of endpoints still due to receive this event. |
| `request` | `id` + `idempotency_key` of the API request that caused the event (if any). |
| `account` | Connect: the connected-account id (present when scope = Connected accounts). |
| `context` | v2 / organization-level: identifies the originating account. |

**Delivery semantics:**
- JSON POST to your URL; **asynchronous by default**.
- **No ordering guarantee.** Creating a subscription can emit `customer.subscription.created`,
  `invoice.created`, `invoice.paid`, `charge.created` in unpredictable relative order. Never assume
  sequence — re-fetch related objects instead of trusting arrival order.
- A few authorization-type events (e.g. `issuing_authorization.request`, Terminal reader `action_*`)
  require a *synchronous* meaningful response and cannot be delegated to organization-level
  destinations — they must hit an account-scoped endpoint that responds in-request.

**Thin event (v2)** — `type` + a `related_object` reference, no embedded snapshot; payload is
unversioned. You must call back: `fetch_related_object()` (current live state) or `fetch_event()` (full
versioned Event honoring your `Stripe-Version` pin). Details + SDK caveats in
reference/event-types-map.md.

## Gotchas

- **Wrong signing secret** — the #1 cause of "No signatures found matching the expected signature". The
  secret from `stripe listen` is **different** from a Dashboard endpoint's secret. Use the one matching
  the sender. Never cross-use CLI vs Dashboard secrets.
- **Re-serialized body** — any framework/middleware that parses, reformats, or re-encodes the body
  before your handler breaks verification. The webhook route needs raw-body access. (Documented for
  Express/Next.js/AWS Lambda API Gateway; the cause — raw-body integrity — is universal.)
- **Tolerance = 0 disables replay protection.** SDKs default to a 300-second (5-minute) tolerance
  window between the signed `t` timestamp and now. Overridable, but never set it to 0. *(The literal
  "300" is corroborated from stripe-ruby / stripe-go SDK source + docs search summary; the fetched
  docs page did not render the number in prose — high confidence, SDK-sourced.)*
- **`invoice.created` 72-hour trap** — if any endpoint doesn't return 200 within 72h, Stripe **delays
  invoice finalization**, and the delay compounds across *every* endpoint on the account (including
  Connect app endpoints). One misbehaving endpoint can stall billing account-wide.
- **`v1.` prefix ≠ your API version** — some event *type names* are literally prefixed `v1.` (e.g.
  `v1.billing.meter.error_report_triggered`); that's the event-API generation, not the value of your
  `Stripe-Version` pin.
- **Silent revenue leak (Stripe Tax)** — `invoice.finalization_failed` with
  `automatic_tax.status = requires_location_inputs` leaves a subscription `active` with no invoice
  collected. Inspect `last_finalization_error`. See reference/reconciliation-and-idempotency.md.
- **Endpoint API-version drift** — the endpoint's own pinned version shapes the Event payload
  independently of your SDK. Mismatch → fields you expect are missing/renamed.

## Testing

Local development uses the Stripe CLI to tunnel real events to `localhost` (see
reference/testing-with-cli.md for the full command set).

```bash
# Forward snapshot/instant events to your local endpoint (prints a whsec_ secret for THIS session)
stripe listen --forward-to localhost:4242/webhooks/stripe

# Fire a realistic example event (built from real API objects)
stripe trigger payment_intent.succeeded
stripe trigger checkout.session.completed

# Filter to specific types
stripe listen --events payment_intent.succeeded,payment_intent.payment_failed \
  --forward-to localhost:4242/webhooks/stripe

# Resend a past event (CLI: up to 30 days; Dashboard "Resend" button: up to 15 days)
stripe events resend evt_XXXX --webhook-endpoint=we_XXXX
```

- The `whsec_` printed by `stripe listen` is scoped to that CLI session/tunnel — use it as your
  endpoint secret while testing locally, not the Dashboard secret.
- Test-mode retries are a few attempts over a few hours; production retries run **up to 3 days with
  exponential backoff**. Both are visible under the endpoint's Event Deliveries log.
- Manual resend does **not** cancel the automatic retry schedule — both can be in flight, so your
  dedupe must be real.
- Thin-event forwarding uses `--forward-thin-to` + `--thin-events` — see reference/testing-with-cli.md.

## Security checklist

- [ ] **Verify `Stripe-Signature` on every request** with the SDK helper before reading the body; on
      failure return 400 and process nothing.
- [ ] Handler reads the **raw, unmodified request body** — no global JSON parser upstream of the route.
- [ ] Signing secret (`whsec_...`) stored in a secret vault / env var, **never** committed; matches the
      specific endpoint (or CLI session) that sends the request.
- [ ] Replay tolerance left at the SDK default (~300s); **never 0**.
- [ ] Endpoint is **HTTPS** in production and only reachable at the exact webhook path.
- [ ] **Ack 2xx fast**, do work in the background — no slow synchronous handlers.
- [ ] **Idempotent processing**: dedupe on `event.id`; persist processed ids atomically with side
      effects.
- [ ] For consequential actions, **re-fetch the object via the API** rather than trusting the payload
      (mandatory for thin events).
- [ ] Check `livemode` if one endpoint receives both test and live traffic.
- [ ] Server-side secret/restricted keys only — never a publishable key. (See shared foundations §1.)

## Reference

- **reference/signature-verification.md** — `Stripe-Signature` header format, SDK `constructEvent`
  usage, the manual HMAC-SHA256 algorithm, replay tolerance, and the raw-body / middleware-ordering
  failure modes with the exact error message and ranked root causes.
- **reference/event-types-map.md** — which events matter for which flow, grouped by product and
  cross-linked to sibling skills (payments, checkout, billing/subscriptions, Terminal, Connect); plus
  the thin-vs-snapshot model and its per-SDK caveats.
- **reference/testing-with-cli.md** — full `stripe listen` / `stripe trigger` / `stripe events resend`
  command set including thin-event and Connect-scoped forwarding, and the CLI-vs-Dashboard secret rule.
- **reference/reconciliation-and-idempotency.md** — idempotent-processing pattern, duplicate scenarios,
  retry/resend windows, out-of-order handling, and reconciliation chains (refund→subscription, access
  grant on `invoice.paid`, the Stripe Tax revenue-leak trap).
- Router: **stripe-suite:integration** (picks the right product skill). Shared foundations (auth, idempotency
  keys, money model, error handling, CLI, testing) are injected across all stripe-* skills.
