# Subscriptions — lifecycle, trials, proration, cancellation, Checkout, tax

Pinned API version **`2026-06-24.dahlia`**. SDK-neutral (raw REST + one-line cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration** `../../integration/reference/foundations.md`. Provisioning is driven by webhooks — see **stripe-suite:webhooks**.

---

## Create a subscription

`POST /v1/subscriptions`

| Param | Notes |
|---|---|
| `customer` | **required** |
| `items` | **required** — array of `{price, quantity}` |
| `collection_method` | `charge_automatically` (default) or `send_invoice` |
| `payment_behavior` | `error_if_incomplete` (default) · `allow_incomplete` · `default_incomplete` · `pending_if_incomplete` |
| `trial_period_days` | simple trial length (see Trials) |
| `trial_settings[end_behavior][missing_payment_method]` | `cancel` · `create_invoice` · `pause` |
| `default_payment_method` | payment method used for this subscription's invoices |
| `automatic_tax[enabled]` | Stripe Tax on this subscription (see Tax) |
| `proration_behavior` | request-time only; see Proration |
| `billing_cycle_anchor` | fix the cycle boundary (e.g. bill everyone on the 1st) |

**Recommended first-payment pattern:** `payment_behavior=default_incomplete` + `expand[]=latest_invoice.payment_intent`. The subscription starts `incomplete` with a PaymentIntent; confirm its `client_secret` client-side (handles 3DS). On success → `active`.

```bash
curl https://api.stripe.com/v1/subscriptions -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d customer=cus_xxx \
  -d "items[0][price]=price_xxx" \
  -d payment_behavior=default_incomplete \
  -d "expand[]=latest_invoice.payment_intent"
```
Cross-SDK: stripe-php `$stripe->subscriptions->create([...])` · stripe-node `stripe.subscriptions.create({...})` · stripe-python `stripe.Subscription.create(...)`.

---

## Status lifecycle (exhaustive)

| Status | Meaning | Transitions to |
|---|---|---|
| `incomplete` | Initial payment required within 23h of creation, OR needs authentication (3DS), OR PaymentIntent `processing` | `active` or `incomplete_expired` |
| `incomplete_expired` | First invoice unpaid after 23h — **terminal**, no charge ever made, invoice voided | none — create a new subscription |
| `trialing` | In trial; safe to provision access | `active` (trial ends + payment succeeds), or `paused` |
| `active` | Good standing — the **latest** invoice resolved (NOT that *all* invoices are paid) | `past_due`, `canceled`, `unpaid` |
| `past_due` | Latest finalized invoice failed/unattempted; retries still active; invoices keep generating | `active`, `canceled`, or `unpaid` (per dunning settings) |
| `unpaid` | All retries exhausted; no more automatic attempts; invoices still created but immediately closed | `active` only if the customer manually pays before due date |
| `canceled` | **Terminal.** `auto_advance=false`. Only `metadata`/`cancellation_details` updatable | none — create a new subscription to resubscribe |
| `paused` | Trial ended with NO default payment method AND `trial_settings.end_behavior.missing_payment_method=pause`. No invoices generated | `active` after a payment method is added + resume |

**Semantic traps:**
- `active` reflects only the latest invoice — for entitlement gating, also check for `past_due`/`unpaid`.
- **23-hour window** applies to on-session `charge_automatically` first payments. Unpaid after 23h → `incomplete_expired` (terminal). A returning customer needs a brand-new subscription; you cannot reactivate.
- **Async payment methods (ACH etc.)** can skip `incomplete` and go straight to `active`. On later failure Stripe voids the invoice but the subscription stays `active` — provisioning logic must not assume `active` ⇒ funds received for async rails.

### PaymentIntent states seen during subscription flow

`succeeded` (→ active/paid) · `requires_payment_method` (card declined → collect a new PM, sub stays `incomplete`) · `requires_action` (3DS needed → client must confirm) · `processing` (async in flight; sub may already be `active`).

---

## Key Subscription object fields

`id`, `customer`, `status`, `items` (`data[].id`, `.quantity`, `.current_period_start`, `.current_period_end`, `.price`), `collection_method`, `billing_cycle_anchor`, `currency`, `created`, `trial_start`, `trial_end`, `trial_settings`, `cancel_at`, `cancel_at_period_end` (bool), `canceled_at`, `cancellation_details`, `default_payment_method`, `latest_invoice`, `pending_setup_intent`, `pause_collection` (`{behavior: keep_as_draft|mark_uncollectible|void, resumes_at}`), `metadata`, `description`, `default_tax_rates`, `livemode`.

Two structural notes:
- **No top-level `current_period_start`/`current_period_end`** on the Subscription — the period lives **per item** on `items.data[].current_period_start/end` (relevant once a subscription can hold items on different cycles).
- **No stored `proration_behavior`** on the object — it is a request-time param only; its effects show up as invoice line items.

---

## Trials

```bash
# Simple
-d trial_period_days=14

# Advanced: what to do if no payment method at trial end
-d "trial_settings[end_behavior][missing_payment_method]=pause"
```

- `trialing` → `active` automatically when the trial ends **and** the first payment succeeds.
- `missing_payment_method=pause`: no PM at trial end → subscription goes `paused` (no invoices generated) until a default PM is added, then you resume it via the API. Other values: `cancel`, `create_invoice`.
- The **`customer.subscription.trial_will_end`** webhook fires ahead of trial end — commonly used to prompt the customer for a card.

---

## Proration

`proration_behavior` is a **request-time param** on subscription updates (plan/quantity/price change), not a stored field.

| Value | Effect |
|---|---|
| `create_prorations` (default) | Creates proration line items but does NOT auto-invoice immediately (except under specific immediate-payment conditions) |
| `always_invoice` | Creates prorations AND invoices immediately |
| `none` | No prorations created at all |

**Triggers prorations:** adding/removing an item, price change, quantity change, adding `trial_end`/`trial_from_plan` to an active sub, resetting `billing_cycle_anchor`, setting `cancel_at` mid-cycle.
**Does NOT trigger:** metadata updates, payment-method change, discount/coupon changes for future invoices, tax settings, retry settings, `cancel_at_period_end`.

**Calculation** — time-based ratio, to-the-second by default:
`prorated_amount = price_difference × (time_remaining / period_length)`.
Example ($10→$20/mo mid-cycle): −$5 credit for unused old rate + $10 charge for remaining new rate = net **+$5**.

### Preview before applying

`POST /v1/invoices/create_preview` with `customer`, `subscription`, `subscription_details[items][]{id, price}`, `subscription_details[proration_date]`. **Reuse the same `proration_date`** on the follow-up subscription update so the preview and the actual charge match exactly.

```bash
curl https://api.stripe.com/v1/invoices/create_preview -u sk_test_...: \
  -d customer=cus_xxx -d subscription=sub_xxx \
  -d "subscription_details[items][0][id]=si_xxx" \
  -d "subscription_details[items][0][price]=price_new" \
  -d "subscription_details[proration_date]=1750000000"
```

**Gotchas:**
- Prorations don't check for unpaid invoices — upgrading while a prior invoice is unpaid can still grant credit for unused time. Use `proration_behavior=none` to avoid.
- Downgrade credits are **not** auto-refunded; upgrade charges are **not** auto-invoiced unless `always_invoice`.
- Proration line items are `discountable=false` — coupons don't apply to them.
- **Subscription Schedules** have TWO proration knobs: a top-level `proration_behavior` for schedule-level updates, plus a per-phase `proration_behavior`.

---

## Cancellation

| Goal | Call |
|---|---|
| Cancel now | `DELETE /v1/subscriptions/{id}` |
| Cancel at period end | `POST /v1/subscriptions/{id}` `cancel_at_period_end=true` — stays `active` until the cycle boundary, then auto-cancels |
| Fixed-duration / staggered phases | **Subscription Schedules** API (separate object with `phases[]`) |

A `canceled` subscription is terminal — resubscribing means creating a new subscription.

---

## Checkout for subscriptions

Set the Checkout Session `mode=subscription` — **required** whenever at least one recurring Price is in `line_items`.

- **Limits:** max 20 recurring + 20 one-time line items per session in subscription mode; one-time items bill only on the initial invoice.
- **Mixed cart:** same `mode=subscription`, mix recurring + one-time Price IDs (or `price_data`) in `line_items`.
- If no `customer` is passed (and not payment mode with `customer_creation=always`), Checkout **auto-creates** a Customer from collected info.
- On completion the session holds a `customer` reference plus either a completed PaymentIntent (payment mode) or an `active`/`incomplete` `subscription` (subscription mode).
- **Do not** update the subscription/invoice for a still-`incomplete` Checkout-created subscription until `checkout.session.completed` fires (or `expire` the session to cancel it).
- Endpoints: `POST /v1/checkout/sessions`, retrieve via `GET /v1/checkout/sessions/{id}`.

---

## Subscription tax basics (Stripe Tax)

Enable per-subscription with `automatic_tax[enabled]=true` (also available on a Checkout Session).

```bash
curl https://api.stripe.com/v1/subscriptions -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d "automatic_tax[enabled]=true" \
  -d customer=cus_xxx \
  -d "items[0][price]=price_xxx"
```

- Requires a valid customer **tax location**: set the customer `address`, optionally `tax[validate_location]=immediately` to fail fast with `customer_tax_location_invalid` rather than at invoice finalization.
- **Preview tax** before the full address is known: `POST /v1/invoices/create_preview` with `customer_details[tax][ip_address]` (coarse), then refine with `customer_details[address]`. Check `automatic_tax.status` — `requires_location_inputs` means insufficient/invalid address data.
- Stripe Tax automatically factors in prorations, discounts, trials, credit notes/refunds — no separate tax math needed.

**Gotchas:**
- Tax is only calculated in jurisdictions where you hold an **active registration** (Dashboard → Tax → Registrations). A missing registration silently yields **zero tax, no error**.
- US addresses need building-level ("rooftop-accurate") precision — adjacent buildings can be in different tax jurisdictions.
- Watch the `invoice.finalization_failed` webhook for `automatic_tax.status=requires_location_inputs` cases that block finalizing/charging.

---

## Key webhook events (handle in stripe-suite:webhooks)

`customer.subscription.created` · `customer.subscription.updated` · `customer.subscription.deleted` · `customer.subscription.trial_will_end` · `invoice.paid` · `invoice.payment_failed` · `invoice.payment_action_required` · `checkout.session.completed`.

---

## Sources

- https://docs.stripe.com/billing/subscriptions/overview
- https://docs.stripe.com/api/subscriptions/object
- https://docs.stripe.com/api/subscriptions/create
- https://docs.stripe.com/api/subscriptions/update
- https://docs.stripe.com/billing/subscriptions/prorations
- https://docs.stripe.com/payments/checkout/build-subscriptions
- https://docs.stripe.com/api/checkout/sessions
- https://docs.stripe.com/billing/quickstart
- https://docs.stripe.com/tax/subscriptions
- https://docs.stripe.com/tax/set-up
- https://docs.stripe.com/tax/products-prices-tax-codes-tax-behavior
