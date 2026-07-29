# Testing (test vs live, test cards, 3DS)

Pinned API version context: `2026-06-24.dahlia`.

## Test vs live mode

- Test mode uses test-mode keys (`sk_test_` / `pk_test_` / `rk_test_`); no real funds move; returns fictional test objects.
- **Never use real card data in test mode** (violates Stripe ToS).
- Manage via Dashboard sandboxes: `dashboard.stripe.com/sandboxes`.
- Best practices: always use test keys in a sandbox; use **PaymentMethod objects rather than raw PANs** in code (limits PCI scope); don't load-test against the live API (use dedicated load-testing setups); explicitly test **decline/error paths**, not just the happy path.

## Common test cards

Any future expiry, any CVC of the stated length.

| Scenario | Number |
|---|---|
| Visa success | `4242424242424242` |
| Mastercard success | `5555555555554444` |
| Amex success | `378282246310005` |
| Discover success | `6011111111111117` |
| Generic decline | `4000000000000002` (`card_declined`) |
| Insufficient funds | `4000000000009995` (`card_declined`) |
| Lost card | `4000000000009987` (`card_declined`) |
| Stolen card | `4000000000009979` (`card_declined`) |
| Expired card | `4000000000000069` (`expired_card`) |
| Incorrect CVC | `4000000000000127` (`incorrect_cvc`) |

## 3D Secure (3DS) test flow

Card numbers:
- `4000000000003220` — 3DS required, succeeds on completion (IE-issued test card).
- `4000008400000027` — 3DS required, succeeds on completion (US-issued test card).
- `4000000000003055` — 3DS supported but not mandatory.
- `4242424242424242` — 3DS supported but card not enrolled; no challenge prompted.
- `4000000032200000` — 3DS required, resolves via frictionless (no-challenge) flow.

API-level (PaymentMethod-based) testing — prefer these over raw PANs in code:
- `pm_card_threeDSecure2Required`
- `pm_card_threeDSecureRequiredChargeDeclined`
- `pm_card_threeDSecureOptional`
- `pm_card_amex_threeDSecureNotSupported`

Raw example:
```
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_...: \
  -d amount=500 -d currency=gbp \
  -d payment_method=pm_card_threeDSecure2Required \
  -d "payment_method_types[]=card"
```

## Local webhook testing

Use the Stripe CLI (`stripe-cli.md`):
```bash
stripe listen --forward-to localhost:4242/webhooks
stripe trigger payment_intent.succeeded
```

## Sources

- https://docs.stripe.com/testing
