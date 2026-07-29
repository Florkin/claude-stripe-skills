# Terminal — On-reader tipping, offline mode, receipts, in-person refunds

Pinned API version `2026-06-24.dahlia`.

## On-reader tipping

The reader can show up to **three suggested tip amounts** before collecting the card, and lets the customer pick one, enter a custom tip, or leave no tip. If the payment succeeds, the tip is folded into the PaymentIntent/Charge `amount` — track it separately via `amount_tip` / `amount_details.tip.amount`.

### Configure the tipping menu
Set fixed amounts and/or percentages per currency on a `Terminal.Configuration`:
```bash
curl https://api.stripe.com/v1/terminal/configurations \
  -X POST \
  -u sk_test_...: \
  -d "tipping[usd][fixed_amounts][]=100" \
  -d "tipping[usd][fixed_amounts][]=200" \
  -d "tipping[usd][fixed_amounts][]=500" \
  -d "tipping[usd][percentages][]=15" \
  -d "tipping[usd][percentages][]=18" \
  -d "tipping[usd][percentages][]=20" \
  -d "tipping[usd][smart_tip_threshold]=1000"
```
`smart_tip_threshold` switches the menu from fixed amounts to percentages above a given order total (in the smallest currency unit) — useful so a flat $2 suggestion doesn't look absurd on a $200 order. Apply the `Configuration` to a reader/location; exact assignment mechanics (per-reader vs per-location default) weren't fully enumerated on the fetched pages — confirm on `docs.stripe.com/terminal/fleet/tipping` before scripting bulk rollout.

### Per-transaction override
Server-driven, at `process_payment_intent` time:
```bash
curl https://api.stripe.com/v1/terminal/readers/{id}/process_payment_intent \
  -u sk_test_...: \
  -d "payment_intent={PAYMENTINTENT_ID}" \
  -d "process_config[skip_tipping]=true"
# or
  -d "process_config[tipping][amount_eligible]=2500"
```
SDK-driven equivalent is `config_override` on `collectPaymentMethod` (`skip_tipping`, `tipping.eligible_amount`) — see `sdk-driven-flow.md` step 3.

- `skip_tipping=true` bypasses the tip screen for that one transaction (e.g. takeout vs dine-in in the same restaurant).
- `tipping[amount_eligible]` / `eligible_amount` caps or scopes what amount tipping percentages apply against.
- You can also disable tipping temporarily for **all** transactions, not just one — via the Configuration, not a one-off param.
- On-**receipt** tipping (customer taps a link/QR after the fact) is a separate, lighter-weight flow — out of scope depth here.

## Offline mode

Lets a reader **keep collecting card payments with no or intermittent connectivity**, storing them locally and forwarding once the connection returns. Available on Bluetooth and internet (smart) readers, and the simulated reader, across iOS/Android/React Native SDKs.

- **Integration constraint (verified):** offline is an **SDK-only** capability — iOS / Android / React Native. It is **not supported with server-driven integrations**, even on smart readers that otherwise support offline. If you need offline, you cannot drive the reader purely from your backend.
- **Precondition — UNVERIFIED:** commonly stated as "the reader must have connected online at that same Location within the last ~30 days, with software updated in that window" (offline is not a cold-start capability). The re-fetched `operate-offline` pages are variant indexes and did not render this requirement, so treat the 30-day figure as unconfirmed and check the reader/platform-specific variant before relying on it. The general principle (a prior online session at the Location is required) is sound; the exact window is not.
- **Mechanics:** payment info is captured at time of sale and written to disk; actual **authorization only happens once connectivity is restored** and the stored payment is forwarded to Stripe. The device can be safely rebooted with payments still queued — they resume forwarding once the SDK re-initializes online.
- **Risk:** because authorization is deferred, a card that would have been **declined at swipe-time can only be discovered as declined after the fact** — the merchant bears that risk for goods/services already handed over. This is the central offline-mode tradeoff to flag to any integrator.
- **Scope:** physical cards **and NFC mobile wallets are both supported** offline — `operate-offline/overview?reader-type=internet` states "Les cartes physiques et les wallets mobiles utilisant la technologie NFC sont pris en charge." (Do not repeat the common "cards only, no wallets" claim — it is contradicted by the primary page.)
- **Enable/configure** via the Dashboard or the Configuration API's `offline` field; the exact parameter surface (queue size, forwarding retry policy) was not fully enumerated on the fetched pages — treat as **UNVERIFIED depth**, confirm on `docs.stripe.com/terminal/fleet/offline-mode` and the reader/network-specific variant (`operate-offline/collect-card-payments`) before relying on specifics beyond what's stated above.

## Reader display / cart

`POST /v1/terminal/readers/{id}/set_reader_display` with `type=cart` plus line items and a total renders the order on the reader's screen before the tip/card step. **Your application computes tax and the total — the reader never does.** Callable multiple times before the customer dips/taps (e.g. as items are added). See `../SKILL.md` step 2 and `server-driven-flow.md` step 2 for the call shape.

## Receipts

If you accept payments via Terminal, card-network rules require you to **offer the customer a receipt** (physical or email).

- **Prebuilt email receipt:** set `receipt_email` on the PaymentIntent at creation. Stripe automatically emails a compliant receipt when the PaymentIntent is captured — this is the simplest compliant path and already includes all card-network-required fields.
- **Custom receipt:** build your own from the fields Stripe exposes on the PaymentIntent once it's confirmed — for printing on a physical receipt printer or a custom in-app view. The exact field list was not enumerated on the fetched page this pass — **UNVERIFIED**, confirm the required-fields set on `docs.stripe.com/terminal/features/receipts` before building a compliance-sensitive custom receipt.

## In-person / Interac refunds

Two different refund paths exist depending on the card network:

- **Every card network except Interac:** refund the ordinary way, off-reader — `POST /v1/refunds` with `charge` or `payment_intent`. No card re-presentation needed. Covered fully in **stripe-suite:payments**.
- **Interac (Canada) is the exception — in-person refund is mandatory and exclusive.** You **cannot** refund an Interac Debit payment via the API's plain `/v1/refunds` or the Dashboard. The cardholder must re-present the same card to the reader, and your app drives the refund through the reader itself:

```bash
curl https://api.stripe.com/v1/terminal/readers/{READER_ID}/refund_payment \
  -u sk_test_...: \
  -d payment_intent=pi_... \
  -d amount=1000
```
Parameters: `charge` or `payment_intent` (one of), `amount` (optional, smallest currency unit — partial refunds supported), `refund_application_fee`, `reverse_transfer` (Connect scenarios — full refund reverses the full fee/transfer, partial refund reverses proportionally). Response is the updated `Reader` with `.action.type = refund_payment` and `.action.status`.

In-person refunds are supported on BBPOS WisePad 3, BBPOS WisePOS E, Stripe Reader S700/S710, and Tap to Pay on iPhone/Android.

## Sources
- https://docs.stripe.com/terminal/features/collecting-tips/on-reader
- https://docs.stripe.com/terminal/fleet/tipping
- https://docs.stripe.com/terminal/features/operate-offline/overview
- https://docs.stripe.com/terminal/fleet/offline-mode
- https://docs.stripe.com/terminal/features/operate-offline/collect-card-payments
- https://docs.stripe.com/terminal/features/receipts
- https://docs.stripe.com/terminal/features/refunds
- https://docs.stripe.com/api/terminal/readers/refund_payment
- https://docs.stripe.com/terminal/payments/regional?integration-country=CA
