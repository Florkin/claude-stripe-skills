# Invoicing lifecycle, collection & dunning (Smart Retries)

Pinned API version **`2026-06-24.dahlia`**. SDK-neutral (raw REST + one-line cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration** `../../integration/reference/foundations.md`. Provisioning/deprovisioning is driven by webhooks, not API responses — see **stripe-suite:webhooks**.

---

## Invoice status lifecycle

`draft` → `open` → `paid` / `uncollectible` / `void`

| Status | Meaning |
|---|---|
| `draft` | Being assembled; not yet finalized; editable; no payment attempted |
| `open` | Finalized — line items locked, `hosted_invoice_url`/`invoice_pdf` now populated. `charge_automatically`: a PaymentIntent is created and Stripe attempts collection. `send_invoice`: customer pays manually before `due_date` |
| `paid` | Collected in full (or `amount_remaining=0` via credit/overpayment) |
| `uncollectible` | Manually marked as not going to be paid (`POST /v1/invoices/{id}/mark_uncollectible`) — stops retries, keeps the invoice on the books for reporting rather than voiding it |
| `void` | Cancelled — never collected, excluded from reporting as revenue |

`auto_advance` (bool) controls whether Stripe automatically finalizes/collects a draft invoice on schedule; `false` requires manual `POST /v1/invoices/{id}/finalize`.

`billing_reason` explains *why* an invoice was created: `subscription_create`, `subscription_cycle` (renewal), `subscription_update` (e.g. proration from an upgrade), `subscription_threshold`, `manual`, `automatic_pending_invoice_item_invoice`, `quote_accept`, `upcoming` (preview only, never a real invoice).

---

## Key fields for collection & dunning

| Field | Purpose |
|---|---|
| `collection_method` | `charge_automatically` (default; Stripe attempts the saved payment method) or `send_invoice` (customer pays manually, e.g. bank transfer, by `due_date`) |
| `amount_due` / `amount_paid` / `amount_remaining` | ints, smallest currency unit |
| `attempt_count` | how many payment attempts made so far on this invoice |
| `next_payment_attempt` | timestamp of the next scheduled automatic retry; `null` once retries stop or for `send_invoice` |
| `due_date` | manual-collection deadline; `null` for `charge_automatically` |
| `hosted_invoice_url` / `invoice_pdf` | customer-facing links, populated once finalized (not on `draft`) |
| `status_transitions` | `{finalized_at, paid_at, marked_uncollectible_at, voided_at}` |
| `parent.subscription_details.subscription` | the owning Subscription — **nested**, not a flat `invoice.subscription` field, in this API generation. **UNVERIFIED** exact shape for `2026-06-24.dahlia` specifically — confirm against `docs.stripe.com/api/invoices/object` for your SDK before relying on the exact path. |

---

## Smart Retries (dunning)

Stripe's default automatic-retry engine for failed subscription invoice payments. **Enabled by default**; configured in Dashboard → **Billing → Revenue Recovery → Retries** (there is no documented public API to set the retry policy itself — it's a Dashboard/account-level setting).

- Uses signals beyond a fixed schedule (device/payment-method activity patterns, locale-aware timing) to pick *when* to retry, rather than a flat "every N days."
- You configure: **how many attempts** and the **retry window** — `1 week` / `2 weeks` / `3 weeks` / `1 month` / `2 months`. Stripe's suggested default is ~8 attempts over 2 weeks.
- Custom (non-Smart) retry schedules are also available — up to 3 retries with your own fixed day intervals, if you disable Smart Retries.
- **Non-retryable declines are respected** — Smart Retries won't hammer a card on a hard decline that retrying can't fix (see Hard vs soft below).

### What happens when retries are exhausted

Configurable end-state (Dashboard → subscription settings) once the retry window closes with no successful payment:

| End-state setting | Result |
|---|---|
| Cancel the subscription | `subscription.status` → `canceled` (terminal) |
| Mark the subscription as unpaid | `subscription.status` → `unpaid`; new invoices still generate but are immediately closed, no further auto-attempts |
| Leave the subscription past due | stays `past_due`; invoices keep generating; only a manual payment (e.g. customer pays via Customer Portal or a `send_invoice` link) can recover it |

### Retry payment-method priority

1. Subscription's own `default_payment_method`
2. Subscription's `default_source` (legacy)
3. Customer's `invoice_settings.default_payment_method`
4. Customer's `default_source` (legacy)

If a subscription has its own default set, updating only the *customer's* default payment method does **not** change what gets retried on that subscription — update the subscription's default too.

---

## Hard vs soft declines

- **Soft decline** — card is valid but the attempt failed for a transient reason (insufficient funds, issuer velocity flag, brief outage). Worth retrying; Smart Retries times these automatically.
- **Hard decline** — card/method cannot be used at all (stolen, closed account, `do_not_honor`-class permanent refusals). Retrying is futile — Stripe skips further attempts and you should prompt the customer for a new payment method instead of waiting on retries.
- The decline reason for a failed attempt is available as `last_payment_error.decline_code` on the underlying PaymentIntent/Charge, and is included in the `invoice.payment_failed` event payload — branch your customer-facing messaging (and whether to still wait for Smart Retries) on this, not just on the fact that it failed.

---

## Key `invoice.*` webhook events

| Event | Fires when |
|---|---|
| `invoice.created` | A new invoice (draft) is created |
| `invoice.finalized` | Draft → `open`; `hosted_invoice_url`/`invoice_pdf` now populated |
| `invoice.paid` | Payment collected in full — the canonical "provision access" / "renewal succeeded" signal |
| `invoice.payment_failed` | An automatic collection attempt failed — includes `attempt_count`, `next_payment_attempt`, decline info |
| `invoice.payment_action_required` | Collection needs customer action (e.g. 3DS) before it can succeed |
| `invoice.marked_uncollectible` | Manually marked uncollectible |
| `invoice.voided` | Invoice voided |
| `invoice.upcoming` | Sent ahead of the next renewal as a heads-up — **preview only**, no invoice object has actually been created yet |
| `invoice.finalization_failed` | Finalization blocked (e.g. Stripe Tax `requires_location_inputs`) |

Handle in **stripe-suite:webhooks**; provision on `invoice.paid`, revoke/flag on exhausted `invoice.payment_failed` sequences or `customer.subscription.deleted`.

---

## Gotchas

- **`invoice.subscription` is nested, not flat**, in current API generations (`parent.subscription_details.subscription`) — code copied from older docs/SDK examples referencing a flat field will break. Confirm the exact shape for `2026-06-24.dahlia` against the live API reference before shipping.
- **`active` subscription status ≠ fully paid invoice** — track `invoice.payment_failed`/`past_due`/`unpaid` explicitly; don't infer payment health from subscription status alone (see `subscriptions.md`).
- **`send_invoice` has no automatic retries** — collection is manual (the customer pays via `hosted_invoice_url` by `due_date`); Smart Retries applies to `charge_automatically` only.
- **Marking uncollectible vs voiding**: `mark_uncollectible` keeps the invoice for accounting/reporting (bad debt); `void` removes it from revenue reporting entirely. Pick based on your accounting treatment, not just "give up on collecting."
- **`invoice.upcoming` has no invoice ID** — it's a preview event, not tied to a persisted object; don't try to fetch/update an "upcoming invoice" by ID from this event.

---

## Testing

```bash
stripe listen --forward-to localhost:4242/webhooks
stripe trigger invoice.paid
stripe trigger invoice.payment_failed
```

Use a card that attaches but declines on renewal (e.g. `4000000000000341`) to exercise `invoice.payment_failed`/dunning without failing the initial charge. Use a Dashboard **test clock** to fast-forward through the Smart Retries window and observe the end-state transition (`canceled`/`unpaid`/`past_due`) without waiting weeks. Full card matrix and CLI setup: **stripe-suite:integration** `../../integration/reference/testing.md` and `../../integration/reference/stripe-cli.md`.

---

## Sources

- https://docs.stripe.com/api/invoices/object
- https://docs.stripe.com/api/invoices/finalize
- https://docs.stripe.com/api/invoices/mark_uncollectible
- https://docs.stripe.com/api/events/types
- https://docs.stripe.com/invoicing/overview
- https://docs.stripe.com/invoicing/integration/workflow-transitions
- https://docs.stripe.com/invoicing/automatic-collection
- https://docs.stripe.com/billing/invoices/subscription
- https://docs.stripe.com/billing/revenue-recovery/smart-retries
- https://docs.stripe.com/billing/subscriptions/webhooks
- https://docs.stripe.com/declines/codes
