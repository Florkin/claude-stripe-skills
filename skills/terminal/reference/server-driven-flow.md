# Terminal — Server-driven flow (in depth)

Pinned API version `2026-06-24.dahlia`. Server-driven means **your backend drives the reader via the Stripe REST API** — no Terminal SDK on the device. Works with **smart (internet-connected) readers only** (S700, S710, T600, WisePOS E, Verifone). Bluetooth mobile readers cannot use this model.

All examples SDK-neutral. Cross-SDK: stripe-php `$stripe->terminal->readers->processPaymentIntent(...)` · stripe-node `stripe.terminal.readers.processPaymentIntent(...)` · stripe-python `stripe.terminal.Reader.process_payment_intent(...)`.

## Prerequisites
- A `Terminal.Location` and a registered reader (`tmr_…`) — see `connection-tokens-and-locations.md`.
- Server-driven needs **no connection token** (that is an SDK-client concern).

> **Limitation — server-driven does not support offline payments.** Per
> docs.stripe.com/terminal/designing-integration, the server-driven model excludes both mobile
> (Bluetooth) readers **and** offline mode. If the deployment needs to keep taking cards through a
> network outage, you must use an SDK integration (iOS / Android / React Native) instead — this is
> a genuine architectural fork, not a config flag. See `features-tipping-offline-receipts.md`.

## 1. Create the PaymentIntent
```bash
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d amount=1000 \
  -d currency=usd \
  -d "payment_method_types[]=card_present" \
  -d capture_method=manual
```
- **`payment_method_types[]=card_present`** required (or `interac_present` for Canadian Interac debit). Terminal does not use `automatic_payment_methods`.
- **`capture_method`**: `manual` → separate capture step (recommended, better reconciliation); `automatic` → captured on authorization.
- `amount` is always computed **server-side** in the smallest currency unit (see the router's `../../integration/reference/foundations.md` for zero-decimal currencies).

## 2. (Optional) display the cart
`POST /v1/terminal/readers/{id}/set_reader_display` — `type=cart`, plus line items + total in `cart`. Your app computes tax/total. Callable multiple times before the dip. See `features-tipping-offline-receipts.md`.

## 3. Process the PaymentIntent on the reader
```bash
curl https://api.stripe.com/v1/terminal/readers/{TERMINALREADER_ID}/process_payment_intent \
  -u sk_test_...: \
  -d "payment_intent={PAYMENTINTENT_ID}" \
  -d "process_config[enable_customer_cancellation]=true"
```
Optional `process_config` knobs (verified): `skip_tipping=true`, `tipping[amount_eligible]=<smallest-unit>`, `enable_customer_cancellation=true`. Response is the `Reader` object; `.action.type` = `process_payment_intent`, `.action.status` typically `in_progress`.

## 4. Get the result — pick one
| Method | How | Notes |
|---|---|---|
| **Webhooks** (recommended) | listen for `terminal.reader.action_succeeded`, `terminal.reader.action_failed`, `terminal.reader.action_updated` | Verify `Stripe-Signature`; see **stripe-suite:webhooks**. |
| **Poll the reader** | `GET /v1/terminal/readers/{id}` → `.action.status`, `.action.failure_code`, `.action.failure_message` | |
| **Poll the PaymentIntent** | `GET /v1/payment_intents/{id}` → status | `requires_payment_method → requires_confirmation → requires_capture` (manual) `→ succeeded` |

## 5. Capture (manual-capture flows only)
```bash
curl https://api.stripe.com/v1/payment_intents/{id}/capture -u sk_test_...:
```
A card-present authorization is valid for **at least two days** — capture before it expires or the hold is
released. **Don't hardcode 2 days:** authorization rules change without notice, so read the
**`capture_before`** field on the Charge (present once the PaymentIntent is confirmed) to get the real
deadline. Partial capture: pass `amount_to_capture`.

Need longer? **Extended authorizations** let you capture up to ~30 days later (29 days 18 hours), subject
to card-brand and merchant-category eligibility — set `capture_method=manual` **and**
`request_extended_authorization=true` at PaymentIntent creation.
Source: https://docs.stripe.com/terminal/features/extended-authorizations

## 6. Cancel an in-flight action
```bash
curl https://api.stripe.com/v1/terminal/readers/{id}/cancel_action -u sk_test_...:
```
Returns `terminal_reader_busy` if an authorization is already mid-flight — you cannot cancel once the card is being authorized.

## Error codes & retry handling (verified)

| `failure_code` / error | Meaning | Handling |
|---|---|---|
| `intent_invalid_state` | PaymentIntent not in `requires_payment_method` | reuse the **same** PI id for retries |
| `terminal_reader_busy` | reader is mid-action | wait, then retry |
| `terminal_reader_timeout` | reader didn't respond | retry |
| `terminal_reader_offline` | reader offline 2+ minutes | check power / network |
| `connection_error` | network hiccup mid-authorization | **query the PI first** to see whether it actually authorized before retrying — avoids a double charge |
| `card_declined` | issuer declined | reuse the same PI, ask for a different card |

### The single most important rule
**Never create a new PaymentIntent to retry a failed collection.** Reuse the same PaymentIntent id. A fresh PI on retry risks **double-authorizing** the customer's card. On `connection_error` specifically, confirm the PI's real status before doing anything.

## Two-step alternative — collect then confirm
Instead of the combined `process_payment_intent`, server-driven also exposes a two-step "inspect before you authorize" path:
- `POST /v1/terminal/readers/{id}/collect_payment_method` — collect the card without authorizing.
- `POST /v1/terminal/readers/{id}/confirm_payment_intent` — authorize afterward.

Use it when you need to inspect the collected method (e.g. surcharge decisions) before charging. **The exact param surface for these two actions was not enumerated on the fetched pages — treat as conceptual (UNVERIFIED specifics) and confirm on docs.stripe.com/api before writing exact code.**

## Sources
- https://docs.stripe.com/terminal/payments/collect-card-payment
- https://docs.stripe.com/api/terminal/readers/process_payment_intent
- https://docs.stripe.com/api/terminal/readers/collect_payment_method
- https://docs.stripe.com/terminal/payments/setup-integration
- https://docs.stripe.com/terminal/designing-integration (server-driven excludes mobile readers + offline)
