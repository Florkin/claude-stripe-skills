---
name: terminal
description: >-
  In-person / point-of-sale payments with Stripe Terminal — physical card readers and Tap to Pay.
  Use when the ask is about accepting a card present, a countertop or handheld reader, or turning a
  phone into a reader. Triggers — "Stripe Terminal", "card reader", "POS", "point of sale",
  "in-person payment", "card present / card_present", "process_payment_intent", "connection token",
  "Tap to Pay on iPhone/Android", "WisePOS E", "Stripe Reader S700 / S710 / T600", "reader location",
  "simulated reader", "on-reader tipping", "offline mode", "in-person / Interac refund".
  Reached from the stripe-suite:integration router when the flow is in-person.
  API version pinned 2026-06-24.dahlia.
model: sonnet
---

# Stripe Terminal (in-person / POS)

Accept **card-present** payments through Stripe-managed hardware readers or Tap to Pay. Terminal reuses the same `PaymentIntent` object as online Payments (see **stripe-suite:payments**) but adds reader hardware, a connection-token handshake, `Location` scoping, and `card_present` as the payment-method type. Fulfilment and result delivery run over the same webhook infrastructure as everything else (see **stripe-suite:webhooks**).

**Pinned Stripe API version: `2026-06-24.dahlia`.** Override per request with the `Stripe-Version` header. Shared foundations (keys, idempotency, money model, error taxonomy, CLI, test cards) are not duplicated here — see the **stripe-suite:integration** router's `../integration/reference/foundations.md`.

All examples are SDK-neutral (raw REST + a one-line cross-SDK note). Nothing here commits to one framework.

---

## When to use / decision tree

Terminal has three integration models. Pick by **where the checkout logic runs** and **what reader you have**.

| Integration model | Reader collects the card, but… | Best for | Route to |
|---|---|---|---|
| **Server-driven** | your **backend** drives the reader via the Stripe REST API (`/terminal/readers/{id}/process_payment_intent`). No Terminal SDK on the device. | Smart (internet-connected) readers only; existing/cloud POS; any language incl. .NET; routing over the internet instead of LAN. **Simplest — no on-device app to maintain.** | `reference/server-driven-flow.md` |
| **SDK-driven** | an **on-device app** (iOS / Android / React Native / JavaScript Terminal SDK) discovers, connects and drives the reader. | Mobile Bluetooth readers (M2, WisePad 3, Chipper 2X BT — these *require* the SDK); custom on-reader checkout UI (loyalty, upsell) on a smart reader's own screen. | `reference/sdk-driven-flow.md` |
| **Tap to Pay** | the **phone itself** is the reader (built-in NFC) — no external hardware. | Software-only acceptance on a compatible iPhone (XS+) or NFC Android device. Included in the iOS / Android / React Native SDKs. | `reference/sdk-driven-flow.md` (Tap to Pay section) |

Two more models exist and get a one-line mention only (out of scope depth): **Standalone mode** (Preview, no-code, on select smart readers) and **third-party POS / gateway** integrations. Confirm on docs.stripe.com before relying on either.

**Decision shortcut:**
- Smart reader (S700 / S710 / T600 / WisePOS E / Verifone) + POS logic already server-side → **server-driven** (start here; it's the least moving parts).
- Need a custom UI *on the reader's own screen*, or you have a **Bluetooth mobile reader** → **SDK-driven** (Bluetooth readers do **not** support server-driven).
- No hardware, phone-only → **Tap to Pay**.

> The user's own readers — **S710** and **T600** — are both internet-connected smart readers, so **both support server-driven** (recommended default) *and* all four SDKs. Tap to Pay does **not** apply to either (that's a phone-as-reader product). Hardware detail: `reference/hardware.md`.

---

## Canonical flow — SERVER-DRIVEN (primary path)

Doc-verified end to end. Prerequisite one-time setup (a `Location` and a registered reader) lives in `reference/connection-tokens-and-locations.md`.

### 0. (SDK-driven only) mint a connection token
Server-driven does **not** need a connection token — that handshake exists so a client SDK can authenticate without ever seeing your secret key. If you go SDK-driven, your backend exposes an endpoint that calls `POST /v1/terminal/connection_tokens` and hands the token to the SDK. Details: `reference/connection-tokens-and-locations.md`.

### 1. Create the PaymentIntent (server)
```bash
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d amount=1000 \
  -d currency=usd \
  -d "payment_method_types[]=card_present" \
  -d capture_method=manual
```
- `payment_method_types[]=card_present` is **required** (use `interac_present` for Canadian Interac). Terminal PaymentIntents are not driven by `automatic_payment_methods`.
- `capture_method=manual` gives a separate capture step (recommended for reconciliation); `automatic` captures immediately on authorization.
- Cross-SDK: stripe-php `$stripe->paymentIntents->create([...])` · stripe-node `stripe.paymentIntents.create({...})` · stripe-python `stripe.PaymentIntent.create(...)`.

### 2. (Optional) show the cart on the reader screen
`POST /v1/terminal/readers/{id}/set_reader_display` with `type=cart`. **Your app computes tax and total — the reader does not.** See `reference/features-tipping-offline-receipts.md`.

### 3. Hand the PaymentIntent to the reader
```bash
curl https://api.stripe.com/v1/terminal/readers/{TERMINALREADER_ID}/process_payment_intent \
  -u sk_test_...: \
  -d "payment_intent={PAYMENTINTENT_ID}" \
  -d "process_config[enable_customer_cancellation]=true"
```
- Optional tip control: `process_config[skip_tipping]=true` or `process_config[tipping][amount_eligible]=<smallest-unit>` (tipping reference below).
- Response is the `Reader` object; the action typically starts as `in_progress`.

### 4. Get the result — three options
- **Webhooks (recommended):** `terminal.reader.action_succeeded`, `terminal.reader.action_failed`, `terminal.reader.action_updated`. Wire these in **stripe-suite:webhooks**.
- **Poll the reader:** `GET /v1/terminal/readers/{id}` → `.action.status` (`in_progress` / `succeeded` / `failed`) plus `.action.failure_code` / `.action.failure_message`.
- **Poll the PaymentIntent:** `GET /v1/payment_intents/{id}` → `requires_payment_method → requires_confirmation → requires_capture` (manual) `→ succeeded`.

### 5. Capture (manual-capture flows)
```bash
curl https://api.stripe.com/v1/payment_intents/{id}/capture -u sk_test_...:
```
**Capture within 2 days or the authorization expires.**

### 6. Cancel an in-flight action (if needed)
`POST /v1/terminal/readers/{id}/cancel_action`. Fails with `terminal_reader_busy` once an authorization is already mid-flight — at that point you cannot cancel.

> **Retry rule (critical): never create a new PaymentIntent to retry.** Reuse the same PaymentIntent id — creating a fresh one risks double-authorizing the customer's card. Full error-code table and retry handling in `reference/server-driven-flow.md`.

**SDK-driven contrast:** instead of the single server-side `process_payment_intent` call, an on-device SDK runs `discoverReaders` → `connectReader` → `collectPaymentMethod(clientSecret)` → `confirmPaymentIntent` (method names conceptual — UNVERIFIED signatures this pass; confirm against the SDK reference). See `reference/sdk-driven-flow.md`.

---

## Key objects & fields

- **`PaymentIntent`** — same object as online (**stripe-suite:payments**), with `payment_method_types` = `["card_present"]` (or `["interac_present"]`). `amount_tip` / `amount_details.tip.amount` carry any on-reader tip.
- **`Terminal.Reader`** (`tmr_…`) — a registered reader. Server-driven actions target it: `process_payment_intent`, `set_reader_display`, `refund_payment`, `cancel_action`. Its `.action` sub-object reports the current/last operation (`status`, `failure_code`, `failure_message`).
- **`Terminal.Location`** (`tml_…`) — a physical place; scopes readers and connection tokens. **Location country must match the account country.**
- **`Terminal.ConnectionToken`** — short-lived, single-use credential your backend mints for a client SDK (SDK-driven only).
- **`Terminal.Configuration`** — reader-level config (tipping menus, and more). Tipping params are verified; the broader param surface (e.g. offline keys) is UNVERIFIED here.
- **Connect:** set the `Stripe-Account` header on connection-token / PaymentIntent creation to act as a connected account.

---

## Gotchas

- **`card_present` is required** on the PaymentIntent; automatic payment methods do not apply to Terminal.
- **Never re-create a PaymentIntent on retry** — reuse the same id (double-auth risk).
- **Manual capture expires in ~2 days** — capture or the hold is released.
- **The reader does not compute tax/total** — your app must, before `set_reader_display` and before processing.
- **Location country == account country** — Terminal only processes local currency for that pairing.
- **Bluetooth mobile readers (M2, WisePad 3, Chipper 2X BT) cannot use server-driven** — SDK only.
- **S700 / S710 restart daily at midnight (PCI)** and disconnect from the POS app each morning — you must reconnect. Admin PIN default `0-7-1-3-9`.
- **Offline mode:** authorization only happens once connectivity returns, so a later decline/tamper can't be recovered — the merchant bears that risk. Supported on **both smart and Bluetooth readers**, but **SDK integrations only (iOS/Android/React Native) — never server-driven**. Don't confuse the two axes: server-driven-vs-SDK is about who drives the reader; offline is about connectivity tolerance. See offline reference.
- **On-reader refunds are Interac-specific** (Canada). Every other card-present refund is an ordinary off-reader `POST /v1/refunds` (no card re-presentation).

---

## Testing

No hardware required — use a **simulated reader** in a sandbox (test mode).

1. Register a simulated reader with a special code at `POST /v1/terminal/readers`: `simulated-wpe`, `simulated-s700`, or `simulated-s710`.
2. Run the server-driven flow normally (create PI → `process_payment_intent`).
3. Simulate a card being presented: `POST /v1/test_helpers/terminal/readers/{id}/present_payment_method` (default needs no body).
4. Terminal test methods (via test-helper presentment): `visa`, `mastercard`, `amex`, `discover`, `interac`; declines `charge_declined`, `charge_declined_insufficient_funds`, `charge_declined_expired_card`, `refund_fail`; PIN scenarios `offline_pin_cvm` / `online_pin_cvm` (PIN `1234`).

Physical test cards (from the Dashboard Terminal shop): the **last 2 digits of the amount drive the outcome** — `00` approved, `05` generic_decline, `55` incorrect_pin, etc. Full matrix + numbers + firmware-update simulation: `reference/testing-simulated-reader.md`.

---

## Security checklist

- [ ] Secret/restricted key **server-side only** — the client SDK gets a **connection token**, never the key.
- [ ] The connection-token endpoint is **authenticated and CSRF-protected** (it is effectively a credential dispenser).
- [ ] Prefer a **restricted key (`rk_`)** scoped to Terminal + Payments resources.
- [ ] **Idempotency-Key** on the PaymentIntent create (and any state-mutating POST).
- [ ] **Amount + tax computed server-side**; the reader never calculates the total.
- [ ] **Verify webhook signatures** (`Stripe-Signature`) on `terminal.reader.*` events — see **stripe-suite:webhooks**.
- [ ] Ship **test mode + simulated reader** first; separate test/live keys per environment.
- [ ] Branch logic on `error.code` / `.action.failure_code`, not on HTTP status or message text.

---

## Reference

- `reference/hardware.md` — full reader lineup (S700, **S710**, **T600**, WisePOS E, Verifone family, M2 / WisePad 3 / Chipper 2X BT, Tap to Pay): connectivity, integration models supported, offline support, per-model gotchas. Each row sourced.
- `reference/server-driven-flow.md` — the primary REST flow in depth: `process_payment_intent`, result delivery, capture, cancel, the full error-code / retry table, and the `collect` + `confirm` two-step alternative.
- `reference/sdk-driven-flow.md` — when the SDK model is required, the `discover → connect → collect → confirm` shape (conceptual), and Tap to Pay device requirements.
- `reference/connection-tokens-and-locations.md` — connection-token minting, `Location` creation, and the three reader-registration methods.
- `reference/testing-simulated-reader.md` — simulated readers, `test_helpers` presentment, Terminal test methods, physical test-card amount-suffix table.
- `reference/features-tipping-offline-receipts.md` — on-reader tipping config + `amount_tip` behavior, offline mode (precondition / risk / supported networks), reader display/cart, receipts (UNVERIFIED).

Sibling skills: **stripe-suite:integration** (router — start there) · **stripe-suite:payments** (shared PaymentIntent lifecycle & capture) · **stripe-suite:webhooks** (`terminal.reader.*` event handling & signature verification) · **stripe-suite:connect** (a platform's connected accounts each taking in-person payments).
