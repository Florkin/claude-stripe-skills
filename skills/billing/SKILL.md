---
name: billing
description: Use for recurring revenue on Stripe — subscriptions, plans/tiers, trials, renewals, cancellation, proration, automated invoicing, usage-based/metered billing (Billing Meters), dunning/Smart Retries, the Customer Portal, and subscription tax basics. Triggers — "subscription", "recurring", "plan", "tier", "trial", "renewal", "cancel subscription", "proration/prorate", "upgrade/downgrade plan", "metered/usage-based billing", "billing meter", "meter event", "invoice/dunning/failed payment/retry", "customer portal", "subscription checkout", "Stripe Tax on subscriptions". Not for one-time payments (see stripe-suite:payments) or marketplace payouts (see stripe-suite:connect). API version pinned 2026-06-24.dahlia.
model: sonnet
---

# Stripe Billing (subscriptions, invoicing, metering)

Recurring revenue on Stripe. This skill covers the **Billing** product family: Products & Prices, the Subscription lifecycle, trials, proration, cancellation, automated Invoicing, usage-based/metered billing, dunning/Smart Retries, the Customer Portal, and subscription-level tax.

**Pinned Stripe API version: `2026-06-24.dahlia`.** The cross-cutting rules — key types & auth, idempotency, money/amount model, error taxonomy, Stripe CLI, test cards — are **not repeated here**; they live in the router **stripe-suite:integration** (`../integration/reference/foundations.md`, `../integration/reference/stripe-cli.md`, `../integration/reference/testing.md`). Every write below still needs an `Idempotency-Key`, a server-side secret/restricted key, and amounts as integers in the smallest currency unit.

All examples are SDK-neutral (raw REST + a one-line cross-SDK note). Nothing here is framework-specific.

---

## When to use / decision tree

You are in the right skill if the ask is about recurring charges. Three decisions shape the integration:

### Decision 1 — Fixed-price vs usage-based

| The customer is billed… | Pricing model | Route |
|---|---|---|
| A fixed amount per interval (per seat, per plan, flat) | `billing_scheme=per_unit`, `recurring.usage_type=licensed` | `reference/prices-and-products.md` |
| By what they consume (API calls, GB, events) | metered Price + **Billing Meters** (report `meter_events`) | `reference/usage-based.md` |
| A blend (base fee + overage) | multiple items on one subscription (one licensed + one metered) | both of the above |

Within the classic Billing API, prefer **Billing Meters** over the legacy `usage_records` model, which is **deprecated** — see `reference/usage-based.md`.

> ⚠️ **Stripe's own current steer on greenfield usage-based billing (verified 2026-07):**
> `docs.stripe.com/billing/subscriptions/usage-based/recording-usage` states the Billing Meters approach
> "is suitable only if you are **already** billing your customers via Billing Meters. For a **new**
> integration, including adding usage-based pricing to existing fixed-rate subscriptions, use
> **Metronome** rather than building custom event recording infrastructure."
> So: existing Billing Meters integration → keep using meters (this skill applies). Brand-new
> usage-based build → evaluate Metronome first (`docs.stripe.com/billing/usage-based`); the meter
> material below then describes the fallback/legacy path, not the default recommendation.

### Decision 2 — Checkout-hosted vs API-built subscription

| Situation | Approach |
|---|---|
| Want the fastest path, Stripe-hosted card collection + SCA/3DS handled for you | **Checkout Session** `mode=subscription` → redirect/embed → fulfil on `checkout.session.completed` |
| Need full UI control, or you already collect the payment method with Elements/a SetupIntent | **Subscriptions API** `POST /v1/subscriptions` directly |
| No-code | Payment Links — **but** tiered & usage-based pricing are **not** supported on Payment Links |

Both land on the same Subscription object; Checkout just does payment-method collection + first-payment confirmation for you. See `reference/subscriptions.md` §Checkout.

### Decision 3 — Customer Portal vs custom self-service

| Situation | Approach |
|---|---|
| You want subscribers to manage plans, payment methods, cancel, view invoices — with minimal build | **Customer Portal** (Stripe-hosted): `POST /v1/billing_portal/sessions` → redirect. See `reference/customer-portal.md` |
| You need a bespoke in-app management UI | Drive the Subscriptions/Invoices APIs yourself |

**Always pair Billing with stripe-suite:webhooks** — provisioning, renewals, dunning and cancellations are driven by `invoice.*` and `customer.subscription.*` events, not by the API response. For collecting/authenticating the payment method itself (Elements, SetupIntents, 3DS), see **stripe-suite:payments**.

---

## Canonical flow — subscription end-to-end

1. **Model the catalogue** as Products & Prices (once, at setup). One Product per pricing-page *row*; one Price per interval/currency variant. Prices are **immutable** — to change a price, create a new one and archive the old.
   ```bash
   # Product
   curl https://api.stripe.com/v1/products -u sk_test_...: -d name="Pro plan"
   # Recurring price: $20.00/month
   curl https://api.stripe.com/v1/prices -u sk_test_...: \
     -H "Idempotency-Key: <uuid-v4>" \
     -d product=prod_xxx -d currency=usd -d unit_amount=2000 \
     -d "recurring[interval]=month"
   ```
   Cross-SDK: stripe-php `$stripe->prices->create([...])` · stripe-node `stripe.prices.create({...})` · stripe-python `stripe.Price.create(...)`. Detail: `reference/prices-and-products.md`.

2. **Have a Customer with a usable payment method.** Either collect it up front (Elements + a SetupIntent — see **stripe-suite:payments**) and set it as the subscription/customer default, or let a Checkout Session collect it (Decision 2).

3. **Create the subscription** (direct-API path):
   ```bash
   curl https://api.stripe.com/v1/subscriptions -u sk_test_...: \
     -H "Idempotency-Key: <uuid-v4>" \
     -d customer=cus_xxx \
     -d "items[0][price]=price_xxx" \
     -d payment_behavior=default_incomplete \
     -d "expand[]=latest_invoice.payment_intent"
   ```
   `payment_behavior=default_incomplete` is the recommended pattern for first-payment SCA: the subscription starts `incomplete` with a PaymentIntent whose `client_secret` you confirm client-side. Cross-SDK: `stripe.subscriptions.create({...})` / `$stripe->subscriptions->create([...])`.

4. **Resolve the first payment.** Confirm the PaymentIntent client-side (3DS if `requires_action`). On success the subscription flips `incomplete` → `active`. If the first invoice stays unpaid **23h**, the subscription becomes `incomplete_expired` (terminal — you must create a new one).

5. **Provision on the webhook, not the API response.** Grant access on `invoice.paid` / `customer.subscription.created` (or `checkout.session.completed` for the Checkout path). Revoke on `customer.subscription.deleted`. See **stripe-suite:webhooks**.

6. **Renewals bill automatically.** Each cycle Stripe creates and (for `charge_automatically`) pays an invoice; you react to `invoice.paid` / `invoice.payment_failed`. Dunning/Smart Retries handle failures — `reference/invoicing-and-dunning.md`.

7. **Let subscribers self-serve** via the Customer Portal (Decision 3) or your own UI over the Subscriptions/Invoices APIs.

### Changing a subscription (upgrade/downgrade/quantity)

`POST /v1/subscriptions/{id}` with new `items` — controlled by `proration_behavior` (`create_prorations` default / `always_invoice` / `none`). Preview the money impact first with `POST /v1/invoices/create_preview`, reusing the same `proration_date` on the actual update so preview and charge match. Detail: `reference/subscriptions.md` §Proration.

### Cancelling

- Immediately: `DELETE /v1/subscriptions/{id}`.
- At period end: `POST /v1/subscriptions/{id}` `cancel_at_period_end=true` (stays `active` until the boundary, then auto-cancels).
- Fixed-term / staggered phases: use **Subscription Schedules** (separate object with phases).

---

## Key objects & fields

- **Product** — a thing you sell (`name`, `id`, `description`, `tax_code`, `default_price`, `active`). A pricing-page *row*.
- **Price** — how a Product is billed. Immutable. `unit_amount` (int, smallest unit) or `unit_amount_decimal`, `currency`, `billing_scheme` (`per_unit`|`tiered`), `type` (`one_time`|`recurring`), `recurring` (`interval`, `interval_count`, `usage_type` `licensed`|`metered`, `meter`), `tiers`/`tiers_mode` (`graduated`|`volume`).
- **Subscription** — `status`, `customer`, `items.data[]` (each with its own `current_period_start/end`, `quantity`, `price`), `collection_method`, `billing_cycle_anchor`, `trial_end`, `cancel_at_period_end`, `default_payment_method`, `latest_invoice`, `pause_collection`, `metadata`. **No** top-level `current_period_*` (it is per-item); **no** stored `proration_behavior` (request-time only).
- **Subscription status** — `incomplete` · `incomplete_expired` (terminal) · `trialing` · `active` · `past_due` · `unpaid` · `canceled` (terminal) · `paused`. Full transition table + semantics: `reference/subscriptions.md`. Note `active` means the *latest* invoice resolved, not that *all* invoices are paid.
- **Invoice** — `status` (`draft`→`open`→`paid`/`uncollectible`/`void`), `collection_method`, `billing_reason`, `amount_due`/`amount_paid`/`amount_remaining` (ints), `attempt_count`, `next_payment_attempt`, `hosted_invoice_url`, `invoice_pdf`, `auto_advance`. Subscription linkage is nested under `parent.subscription_details.subscription` in this API generation (see Gotchas). Detail: `reference/invoicing-and-dunning.md`.
- **Billing Meter** — `event_name`, `default_aggregation.formula` (`count`|`sum`|`last`), `customer_mapping`, `value_settings`, `status`. Report usage via `POST /v1/billing/meter_events`. Detail: `reference/usage-based.md`.

---

## Gotchas

- **Prices are immutable.** Never mutate `unit_amount`; create a new Price and archive (`active=false`) the old. Same for Products.
- **`active` ≠ fully paid.** It reflects only the latest invoice. Track `past_due`/`unpaid` explicitly for entitlement decisions.
- **23-hour incomplete window** (on-session, `charge_automatically` first payment): unpaid after 23h → `incomplete_expired`, terminal, invoice voided. Returning customers need a *new* subscription — you cannot reactivate.
- **Async payment methods (ACH etc.)** can skip `incomplete` and go straight to `active`; on later failure Stripe voids the invoice but the subscription stays `active`. Adjust provisioning logic accordingly.
- **Checkout-created subscriptions** start `incomplete` — don't update the subscription/invoice until `checkout.session.completed` fires (or `expire` the session to cancel).
- **Proration doesn't check for unpaid invoices** — an upgrade can grant credit for unused time even while a prior invoice is unpaid. Use `proration_behavior=none` to avoid. Proration line items are `discountable=false` (coupons don't apply).
- **Downgrade credits are not auto-refunded; upgrade charges are not auto-invoiced** unless `proration_behavior=always_invoice`.
- **Retry payment-method priority**: subscription `default_payment_method` → subscription `default_source` → customer `invoice_settings.default_payment_method` → customer `default_source`. If the subscription has its own default, changing only the *customer* default won't affect its retries.
- **Mixed intervals** in one subscription require Flexible Billing mode; otherwise all recurring Prices must share `recurring.interval`. Max recurring period is 3 years.
- **Invoice `subscription` field is version-sensitive** — this API generation nests it under `parent.subscription_details.subscription`; older SDK examples may still show a flat `invoice.subscription`. Flagged UNVERIFIED for the exact `2026-06-24.dahlia` shape — confirm against `docs.stripe.com/api/invoices/object` for your SDK. See `reference/invoicing-and-dunning.md`.
- **Legacy `usage_records`** is deprecated — do not build new metered billing on it; use **Billing Meters** (`reference/usage-based.md`).
- **Stripe Tax yields zero tax silently** in jurisdictions where you hold no active registration — it is not an error. See `reference/subscriptions.md` §Tax.

---

## Testing

Use test-mode keys in a Dashboard sandbox (no real funds). Full card matrix, 3DS cards/PaymentMethod IDs, and CLI setup are in the router: **stripe-suite:integration** `../integration/reference/testing.md` and `../integration/reference/stripe-cli.md`. Billing-specific tips:

- **Trigger the recurring events locally**:
  ```bash
  stripe listen --forward-to localhost:4242/webhooks
  stripe trigger invoice.paid
  stripe trigger invoice.payment_failed
  stripe trigger customer.subscription.deleted
  ```
- **Test dunning/decline paths** with declining cards (e.g. `4000000000000341` attaches but fails on renewal) — verify your `invoice.payment_failed` handling, not just the happy path.
- **Test SCA on first payment** with a 3DS-required PaymentMethod (`pm_card_threeDSecure2Required`) and `payment_behavior=default_incomplete`.
- **Fast-forward billing cycles** in a sandbox via the Dashboard test clock to observe renewal invoices and retries without waiting a month.
- **Metered billing**: report `POST /v1/billing/meter_events` in test mode and confirm the aggregated quantity lands on the next draft invoice.

---

## Security checklist

- [ ] Secret/restricted keys **server-side only**; prefer a scoped restricted key (`rk_`) for the Billing resources you touch.
- [ ] **Idempotency-Key** on every create/update (subscriptions, prices, meter events, portal sessions).
- [ ] **Amounts and Price IDs resolved server-side** against your catalogue — never trust a client-supplied `unit_amount` or `price`.
- [ ] **Provision/deprovision on verified webhooks** (`invoice.paid`, `customer.subscription.deleted`), never on the client redirect — signature-verify every event (see **stripe-suite:webhooks**).
- [ ] **Test mode first**, with a test clock for the renewal/dunning paths, before going live.
- [ ] Portal **`return_url`** points to a route you control; treat the returned portal `url` as single-use.
- [ ] Surface `error.message` to users but branch logic on `error.type`/`error.code`.

---

## Reference

- `reference/prices-and-products.md` — catalogue modelling, pricing models (flat/graduated/volume/usage/inline `price_data`), immutability & archiving, compatibility matrix.
- `reference/subscriptions.md` — full status lifecycle & transitions, create/update params, trials, proration (preview flow), cancellation & schedules, Checkout-for-subscriptions, subscription tax basics.
- `reference/usage-based.md` — Billing Meters (meter object, `meter_events`, aggregation, attaching to a metered Price), legacy `usage_records` migration, throughput notes.
- `reference/invoicing-and-dunning.md` — invoice lifecycle & fields, Smart Retries/dunning, hard vs soft declines, direct-debit retry limits, retry payment-method priority, key events.
- `reference/customer-portal.md` — portal session creation, configuration, configurable capabilities.

Sibling skills: **stripe-suite:integration** (router + shared foundations) · **stripe-suite:payments** (collect/confirm the payment method, SetupIntents, 3DS) · **stripe-suite:webhooks** (`invoice.*` & `customer.subscription.*` event handling + signature verification).
