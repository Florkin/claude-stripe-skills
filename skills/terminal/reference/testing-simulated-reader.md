# Terminal — Testing with the simulated reader

Pinned API version `2026-06-24.dahlia`. No physical hardware required to build and test a Terminal integration end to end — Stripe provides a **simulated reader** for both integration models, plus **physical test cards** for once you have real hardware in test mode.

## Simulated reader — registration (server-driven)

Register a simulated reader like any other, using a special registration code instead of one read off a physical device (see `connection-tokens-and-locations.md`):

```bash
curl https://api.stripe.com/v1/terminal/readers \
  -u sk_test_...: \
  -d registration_code=simulated-wpe \
  -d location={{LOCATION_ID}}
```
Codes: `simulated-wpe` (WisePOS E), `simulated-s700`, `simulated-s710`. Register once, reuse the resulting `tmr_…` id across test runs.

## Simulated reader — SDK-driven

The SDKs (JavaScript, iOS, Android) ship a built-in simulated reader — no registration call needed. Discover it explicitly:
```javascript
const discoverResult = await terminal.discoverReaders({ simulated: true });
```
Then `connectReader` / `collectPaymentMethod` / `processPayment` proceed exactly as with real hardware (`sdk-driven-flow.md`). No UI is rendered by the simulator — confirm behavior through the resolved SDK calls, not visually. Configure its behavior with `setSimulatorConfiguration(...)` (test card number, simulated tip amount, timeout/decline scenarios); this configuration is reset after each `processPayment` call.

## Simulating card presentment (server-driven)

After `process_payment_intent` puts the simulated reader's action into `in_progress`, trigger the (fake) card tap with the test-helper endpoint:

```bash
curl -X POST https://api.stripe.com/v1/test_helpers/terminal/readers/{READER_ID}/present_payment_method \
  -u sk_test_...:
```
No body needed for the default case (`card_present` → Visa `4242424242424242`, `interac_present` → `4506445006931933`). Response is the updated `Reader` with `.action.status` and, on success, `.action.process_payment_intent.payment_intent`.

To drive a specific outcome, pass `card_present[number]` (or the equivalent test-method shorthand) with one of the values below.

## Test card numbers / methods and outcomes

| Number | Method / brand | Behavior |
|---|---|---|
| `4242424242424242` | `visa` | Approved |
| `5555555555554444` | `mastercard` | Approved |
| `378282246310005` | `amex` | Approved |
| `6011111111111117` | `discover` | Approved |
| `3566002020360505` | `jcb` | Approved |
| `4506445006931933` | `interac` | Approved (Canada; no contactless support) |
| `6280000360000978` | `eftpos_au_debit` | Approved (Australia) |
| `4001007020000002` | `offline_pin_cvm` | Simulates offline PIN; sets `cardholder_verification_method` = `offline_pin` |
| `4001000360000005` | `online_pin_cvm` | Simulates online PIN; sets `cardholder_verification_method` = `online_pin` |
| `4000008260000075` | `offline_pin_sca_retry` | SCA-retry flow, offline PIN |
| `4000002760000008` | `online_pin_sca_retry` | SCA-retry flow, online PIN |
| `4000000000000002` | `charge_declined` | Declined, `card_declined` |
| `4000000000009995` | `charge_declined_insufficient_funds` | Declined, `insufficient_funds` |
| `4000000000009987` | `charge_declined_lost_card` | Declined, `lost_card` |
| `4000000000009979` | `charge_declined_stolen_card` | Declined, `stolen_card` |
| `4000000000000069` | `charge_declined_expired_card` | Expired-card error |
| `4000000000000119` | `charge_declined_processing_error` | Processing error |
| `4000005360000008` | `refund_fail` | Payment succeeds; a later **async** refund fails with `expired_or_canceled_card` |

PIN scenarios use PIN **`1234`**. Setup Intents on error test cards return `setup_intent_authentication_failure`.

## Physical test cards (real hardware, test mode)

Order physical test cards from the Dashboard's [Terminal Shop](https://dashboard.stripe.com/terminal/shop). They only work with **pre-certified Stripe readers in test mode** — default PIN `1234`.

Outcome is driven by the **last two digits of the charge amount**:

| Suffix | Result |
|---|---|
| `00` | Approved |
| `01` | Declined — `call_issuer` |
| `02` | Requires card insertion + PIN (enter `1234`) |
| `03` | Requires PIN entry (any 4 digits) |
| `05` | Declined — `generic_decline` |
| `55` | Declined — `incorrect_pin` |
| `65` | Declined — `withdrawal_count_limit_exceeded` |
| `75` | Declined — `pin_try_exceeded` |

Example: **$25.00** → approved; **$10.05** → declined `generic_decline`. For **zero-decimal currencies**, use the rightmost two digits of the integer amount the same way (e.g. ¥105 → `generic_decline`).

Regional physical cards: **Interac** (Canada, `interac_present`, no contactless, in-person refund only) and **eftpos** (Australia, `eftpos_au_debit`, same amount-suffix outcomes as standard cards) — both orderable from the same Terminal Shop.

## Test mode specifics / gotchas

- Mobile wallets (Apple Pay / Google Pay) are **not available** in Terminal test mode.
- Simulator configuration set via `setSimulatorConfiguration` (JS/iOS/Android) or via `present_payment_method` params **persists ~30 minutes** between a `collect` and a later `confirm` step in the two-step flow.
- Reader firmware/config **update simulation** exists on iOS/Android/React Native (`TestReaderUpdate.required(...)`, `.available(...)`, `.lowBattery()`, `.random()`, etc.) for exercising the update-during-connect path without waiting on a real rollout — platform-specific, see the SDK reference for exact builder syntax.
- Keep test-mode and live-mode reader registrations separate — a simulated/test-card reader registration does not carry over to live mode.

## Sources
- https://docs.stripe.com/terminal/testing
- https://docs.stripe.com/terminal/payments/setup-integration
- https://docs.stripe.com/terminal/references/api/js-sdk
