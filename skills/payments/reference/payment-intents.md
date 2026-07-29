# PaymentIntents — full lifecycle & every status (reference)

Pinned API version: **`2026-06-24.dahlia`**. Companion to `../SKILL.md`. SDK-neutral (raw REST + one-line
cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration**
`../../integration/reference/foundations.md`.

The PaymentIntent (PI) tracks a single payment attempt through Stripe's fraud/authentication/capture
pipeline. Every route in `../SKILL.md` (Payment Links, Checkout, Payment Element, raw API) ultimately drives
one of these objects.

---

## Create

`POST /v1/payment_intents`

| Param | Notes |
|---|---|
| `amount` | **required** — integer, smallest currency unit |
| `currency` | **required** — 3-letter ISO, lowercase |
| `automatic_payment_methods[enabled]` | let Stripe pick methods to offer (recommended over hardcoding `payment_method_types[]`); `[allow_redirects]='never'` to forbid redirect-based methods |
| `capture_method` | `automatic` (default) \| `automatic_async` \| `manual` |
| `confirmation_method` | `automatic` (default) \| `manual` — see Confirmation methods below |
| `customer` | attach to a Customer for reuse/saved methods |
| `payment_method` | attach a PaymentMethod at creation time |
| `setup_future_usage` | `on_session` \| `off_session` — save the method for a future charge |
| `metadata` | your own reconciliation keys (order id, etc.) |
| `statement_descriptor` / `statement_descriptor_suffix` | what appears on the customer's statement |
| `application_fee_amount` / `transfer_data` | Connect-only — see **stripe-suite:connect** |

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d amount=1099 -d currency=usd \
  -d "automatic_payment_methods[enabled]=true"
```
Cross-SDK: stripe-node `stripe.paymentIntents.create({...})` · stripe-php
`$stripe->paymentIntents->create([...])` · stripe-python `stripe.PaymentIntent.create(...)`.

Create the PI **as soon as the amount is known** (e.g. cart ready for checkout), not at the very last
click — this lets you attach `client_secret` early and reuse the same PI across an abandoned/resumed
session.

---

## Status reference (exhaustive)

| Status | Meaning | How you get here | How you leave |
|---|---|---|---|
| `requires_payment_method` | Initial state; also where a **failed** attempt bounces back to | Just created; or a confirm attempt failed | Attach + confirm a payment method → `requires_confirmation`/`requires_action`/`processing`/`succeeded` |
| `requires_confirmation` | A payment method is attached, ready for the explicit `confirm` call | `confirmation_method=manual` and a PM was attached without confirming | `confirm` call |
| `requires_action` | Customer must complete an action — almost always 3D Secure | Confirm triggered SCA/3DS | Customer completes the challenge → `processing`/`succeeded`; abandons/fails → `requires_payment_method` |
| `processing` | In flight, no further client action | Async payment method (ACH, bank debit — can take **days**), or between action-completion and settlement | Async settlement → `succeeded` or `requires_payment_method` (on later failure) |
| `requires_capture` | Authorized, funds held, awaiting your explicit `capture` call | `capture_method=manual` and confirmation/authentication succeeded | `capture` → `succeeded` (or `processing` for some async rails); or `cancel` → `canceled` (auto-releases the hold) |
| `succeeded` | Funds captured/secured | `capture` call, or automatic-capture confirm completed | **Terminal** for the happy path — refund via Refunds API from here |
| `canceled` | Permanently invalidated | Explicit `cancel` call while in a cancelable status | **Terminal** — no resuming; create a new PI |

There is no separate `failed` status object-level — a failed confirmation attempt reverts the PI to
`requires_payment_method` so the customer can retry on the **same** PaymentIntent (check
`last_payment_error` for why).

---

## Confirm

`POST /v1/payment_intents/{id}/confirm`

| Param | Notes |
|---|---|
| `payment_method` | required unless already attached |
| `return_url` | required whenever a redirect-based action might be needed |

Cross-SDK: stripe-js `stripe.confirmPayment({elements, confirmParams:{return_url}})` (client-side, the
normal path) or server-side `stripe.paymentIntents.confirm(id, {...})` for server-driven flows.

### Confirmation methods

- **`automatic`** (default) — the client (Stripe.js/mobile SDK) attaches a payment method and confirms
  in one call; `requires_confirmation` is typically skipped entirely.
- **`manual`** — you explicitly call `confirm` server-side after attaching a payment method — used for
  server-driven / no-frontend-Stripe.js flows (e.g. saved-card off-session charges, custom multi-step
  wizards). You are responsible for relaying `next_action` to the client if one is returned.

---

## Capture: automatic vs manual

| | `automatic` (default) | `manual` |
|---|---|---|
| Behavior | Authorize + capture in one step during confirm | Authorize only → `requires_capture`; separate `capture` call moves to `succeeded` |
| Use when | Standard "charge now" flow | You must delay charging (inventory check, fraud review, ship-then-charge), or expect same-transaction cancellations |
| Hold window | n/a | **Card-network dependent** — typically ~5–7 days for card-not-present (Visa ≈4d18h–5d, Mastercard/Amex/Discover 7d); shorter for card-present. JPY can extend to 30 days. Uncaptured after the window → auto-canceled, funds released, **not** recoverable |
| Partial capture | n/a | `amount_to_capture` < authorized amount; **releases the remainder automatically**; only one capture per authorization for most payment methods |

```bash
# Capture (full or partial)
curl https://api.stripe.com/v1/payment_intents/pi_123/capture \
  -u sk_test_...: \
  -d amount_to_capture=750
```

**Why manual capture can save money:** canceling an **uncaptured** authorization avoids the card-network
refund fee that a post-capture refund does not recoup — prefer manual capture + cancel over
automatic capture + refund when you expect a meaningful pre-fulfilment cancellation rate.

---

## Cancel

`POST /v1/payment_intents/{id}/cancel`

Allowed from: `requires_payment_method`, `requires_capture`, `requires_confirmation`, `requires_action`,
and — for specific async payment methods only (ACH, ACSS, AU BECS, BACS, NZ BECS, SEPA) —
`processing`. **Not** allowed once `succeeded` (refund instead).

| Param | Notes |
|---|---|
| `cancellation_reason` | `duplicate` \| `fraudulent` \| `requested_by_customer` \| `abandoned` |

Canceling a `requires_capture` PI **automatically refunds** any `amount_capturable` — no separate refund
call needed for the uncaptured hold.

---

## `client_secret`

Returned on create; the client uses it (never the secret key) to confirm/retrieve **that one**
PaymentIntent via Stripe.js/mobile SDKs. Treat as sensitive: HTTPS transport only, never logged, never
embedded in a URL, never handed to a third party — anyone holding it can attempt to complete the payment.

---

## Best practices

- **Reuse, don't recreate.** An interrupted checkout should retrieve and reuse the existing PI (its
  `client_secret`) rather than creating a new one — avoids duplicate authorizations and duplicate
  webhook noise.
- **Idempotency key on create** — derive it from the cart/session id so retried requests (network blips,
  double-clicks) don't spawn duplicate PIs.
- **Amount is server-set, always.** Never trust a client-supplied amount.
- **Fulfil on `payment_intent.succeeded`**, not the client-side confirm resolution — see
  **stripe-suite:webhooks**.
- **`last_payment_error`** — inspect after a failed confirm for the decline/error detail surfaced back to
  `requires_payment_method`.

---

## Sources

- https://docs.stripe.com/payments/paymentintents/lifecycle
- https://docs.stripe.com/api/payment_intents/create
- https://docs.stripe.com/api/payment_intents/confirm
- https://docs.stripe.com/api/payment_intents/capture
- https://docs.stripe.com/api/payment_intents/cancel
- https://docs.stripe.com/api/payment_intents/object
- https://docs.stripe.com/payments/place-a-hold-on-a-payment-method
- https://docs.stripe.com/payments/accept-a-payment?payment-ui=elements&api-integration=paymentintents
