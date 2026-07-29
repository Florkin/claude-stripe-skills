---
name: payments
description: >
  Use to accept a ONE-TIME / on-demand payment for your own business with Stripe — the
  PaymentIntent-based flow and the four surfaces that sit on top of it. Covers choosing between
  Payment Links (no-code), Checkout Sessions (low-code, Stripe's default), Payment Element / Elements
  (custom UI), and raw PaymentIntents (max control); the PaymentIntent lifecycle & statuses; automatic
  vs manual (authorize-then-capture) capture; SCA / 3D Secure handling; and refunds vs cancel. For
  recurring charges route to stripe-suite:billing; for marketplace payouts route to stripe-suite:connect; for the
  authoritative fulfilment signal route to stripe-suite:webhooks. Triggers — "accept a payment", "one-time
  payment", "PaymentIntent", "client_secret", "confirm payment", "Checkout Session", "Payment Element",
  "Elements", "Payment Link", "capture / manual capture / authorize", "requires_action / requires_capture",
  "3D Secure / 3DS / SCA / next_action", "refund / cancel a payment". API version pinned 2026-06-24.dahlia.
model: sonnet
---

# Stripe Payments (one-time payments)

Accepting a single, on-demand payment for **your own** business. Every route below resolves to the
same core object — the **PaymentIntent** — which tracks the money through its lifecycle. The four
routes differ only in how much UI Stripe builds for you vs how much you build yourself.

**Pinned Stripe API version: `2026-06-24.dahlia`.** Override per request with the `Stripe-Version`
header; each webhook endpoint pins its own version at creation (independent of your SDK/API pin).
Foundations (keys, idempotency, money model, errors, CLI, testing) come from **stripe-suite:integration** —
don't re-derive them here.

Not a one-time payment? **Recurring / subscription / trial / metered / invoice → stripe-suite:billing.**
**Platform / marketplace / split funds → stripe-suite:connect.** New to Stripe? Start at **stripe-suite:integration**.

All examples are SDK-neutral (raw REST + a one-line cross-SDK note). Nothing here is framework-specific.

---

## When to use / decision tree

Two axes: **how much control** you need over the UI, and **how much code** you're willing to write.
Default down the list — only move further down when a built-in you need is missing.

| Route | Pick it when | Code | Detail |
|---|---|---|---|
| **Payment Links** | No dev resources; a shareable URL / QR / buy-button is enough (quick sell, donation) | None | `reference/checkout.md` |
| **Checkout Sessions** | Fast online checkout; you want built-in tax, discounts, shipping, address collection, automatic 3DS, duplicate-payment prevention — **Stripe's recommended default** | Minimal (one server call + redirect or embed) | `reference/checkout.md` |
| **Payment Element / Elements** | You need your own page layout/branding but don't want to hand-build a card form (100+ methods, Link autofill, localization, mandates handled) | Medium | `reference/payment-element.md` |
| **Raw PaymentIntents** | Fully custom multi-step / server-driven / no-UI flows, non-standard capture timing, or marketplace splits — you own tax/discounts/shipping logic | Most | `reference/payment-intents.md` |

Recommended ranking: **Payment Links → Checkout Sessions → Elements → raw PaymentIntents.** Reach for a
lower row only when the row above can't express what you need.

- A **Payment Link** generates a Checkout Session per purchase under the hood.
- A **Checkout Session** (`mode: payment`) creates and manages a PaymentIntent for you.
- **Payment Element** can run either on the Checkout Sessions API (`ui_mode: embedded`) or directly on
  the PaymentIntents API — same UI component, different backend.
- Let **dynamic payment methods** (`automatic_payment_methods[enabled]=true`) choose which methods to
  show rather than hardcoding `payment_method_types[]`.

---

## Canonical flow — PaymentIntent (the one to know)

The shape every route reduces to. Full object detail in `reference/payment-intents.md`.

1. **Server: create the PaymentIntent** as soon as the amount is known. Set `amount` **server-side**
   (never trust a client-supplied amount) in the currency's smallest unit. Add an **idempotency key**
   derived from the cart/session id to avoid duplicate intents on retry.
   ```bash
   curl https://api.stripe.com/v1/payment_intents \
     -u sk_test_...: \
     -H "Idempotency-Key: <uuid-v4>" \
     -d amount=1099 \
     -d currency=usd \
     -d "automatic_payment_methods[enabled]=true"
   ```
   Cross-SDK: stripe-php `$stripe->paymentIntents->create([...])` · stripe-node
   `stripe.paymentIntents.create({...})` · stripe-python `stripe.PaymentIntent.create(...)`.

2. **Server → client: return the `client_secret`** over your own authenticated, TLS endpoint. It lets
   the client confirm/retrieve this one PaymentIntent — the secret key never leaves the server.

3. **Client: confirm.** With Stripe.js / a mobile SDK, passing a `return_url` so redirect-based
   authentication (e.g. 3DS) can come back:
   ```js
   const {error} = await stripe.confirmPayment({
     elements,
     confirmParams: { return_url: 'https://example.com/order/123/complete' },
   });
   // error.message shown inline on failure; otherwise the customer is redirected to return_url
   ```
   If auth is needed, status becomes `requires_action` and Stripe.js drives the challenge
   automatically. `redirect: 'if_required'` skips the redirect when no action is needed (SPA-friendly).

4. **Fulfil on the webhook, not the client redirect.** The client redirect is a UX signal only — the
   customer can navigate away before any client-side code runs, and polling is rate-limit-risky. The
   authoritative success signal is the server-side webhook `payment_intent.succeeded`. Reconcile via
   your own `metadata` order id. See **stripe-suite:webhooks**.

**Interrupted checkout?** Retrieve and **reuse the same PaymentIntent** rather than creating a new one.

---

## Key objects & fields

**PaymentIntent statuses** (see `reference/payment-intents.md` for transitions):

| Status | Meaning |
|---|---|
| `requires_payment_method` | Initial state, or after a failed attempt (bounces back here — retry on the same intent) |
| `requires_confirmation` | Payment method attached, ready to confirm (often skipped — attach + confirm in one call) |
| `requires_action` | Customer action needed (typically 3DS) — inspect `next_action` |
| `processing` | In flight; the wait state for async methods (ACH/bank transfer — can last days) |
| `requires_capture` | Authorized, awaiting a separate manual `capture` call (`capture_method: manual`) |
| `succeeded` | Funds captured/secured — safe to fulfil |
| `canceled` | Permanently invalidated; cannot be resumed |

**Core endpoints:**
- Create `POST /v1/payment_intents` — required `amount`, `currency`; optional `capture_method`
  (`automatic` default | `manual`), `confirmation_method`, `automatic_payment_methods[enabled]=true`,
  `customer`, `metadata[...]`.
- Confirm `POST /v1/payment_intents/:id/confirm` — `payment_method`, `return_url`.
- Capture `POST /v1/payment_intents/:id/capture` — `amount_to_capture` (optional; only valid at
  `requires_capture`).
- Cancel `POST /v1/payment_intents/:id/cancel` — `cancellation_reason`.

**`client_secret`** — returned on create; used client-side to confirm/retrieve without a secret key.
Transmit over TLS only; **never log it, embed it in a URL, or share it with third parties.**

**Capture:** `automatic` (default) authorizes + captures in one confirm → straight to `succeeded`.
`manual` authorizes only → `requires_capture`; funds held until you call `capture`. Prefer manual when
you must delay charging (inventory/fraud check) or expect high near-transaction refund volume —
**canceling an uncaptured intent avoids card-network refund fees** a post-capture refund does not
recoup. Details: `reference/payment-intents.md`.

---

## Gotchas

- **Set `amount` server-side.** A client-supplied amount lets a caller set their own price.
- **Fulfil on the webhook, not the redirect.** Client-side status is for UX messaging only; do not run
  fulfilment logic client-side. Polling the API for status is explicitly discouraged (rate limits).
- **Reuse, don't recreate.** Resuming an interrupted checkout should retrieve the existing
  PaymentIntent; an idempotency key derived from the cart/session id prevents duplicates.
- **Refund ≠ cancel.** Cancel works only pre-capture (or on `processing` for specific async methods);
  refunds apply only after `succeeded`. Once `succeeded`, cancel is impossible — refund instead.
- **3DS is not opt-in.** Stripe's mandatory SCA rules run automatically for regulated regions,
  regardless of whether you request 3DS. Handle `requires_action` in every card flow.
- **Mode discipline.** Test keys hit simulated networks (no real money); never send live keys
  client-side; never use real card numbers in test mode.
- **Legacy `Charge`.** Modern flows use `PaymentIntent` — don't build new integrations on `Charge`.
- **Stripe Tax users:** refunds must be recorded as tax **reversals** — see `reference/refunds-and-sca.md`.

---

## Testing

- Test-mode keys (`sk_test_` / `pk_test_` / `rk_test_`) in a Dashboard sandbox; no real funds move.
- Quick cards (any future expiry, any CVC): Visa success `4242424242424242` · generic decline
  `4000000000000002` (`card_declined`) · insufficient funds `4000000000009995`.
- 3DS: card `4000000000003220` (required, then succeeds) or PaymentMethod id
  `pm_card_threeDSecure2Required` for API-level tests (avoids raw PANs / PCI scope).
- Local webhooks: `stripe listen --forward-to localhost:4242/webhooks` then
  `stripe trigger payment_intent.succeeded`.
- Full test-card matrix, 3DS cards/PaymentMethod IDs, and CLI usage live in **stripe-suite:integration**
  (`../integration/reference/testing.md`, `../integration/reference/stripe-cli.md`).
  3DS specifics: `reference/refunds-and-sca.md`.

---

## Security checklist

- [ ] Secret/restricted keys **server-side only** (env vars / vault); prefer a scoped restricted key (`rk_`).
- [ ] **Test mode first**; separate test/live keys per environment.
- [ ] **`amount` computed server-side** and validated against your catalogue.
- [ ] **Idempotency-Key** on every state-mutating POST (create/confirm/capture/cancel, refunds).
- [ ] Return the **`client_secret`** to the client — never the secret key; never log the client_secret.
- [ ] **Fulfil on a signature-verified webhook** (`payment_intent.succeeded`), not the client redirect — **stripe-suite:webhooks**.
- [ ] Surface `error.message` to users but branch logic on `error.type` / `error.code`.

---

## Reference

- `reference/payment-intents.md` — full lifecycle, status transitions, create/confirm/capture/cancel, fields, `client_secret`, automatic vs manual capture, best practices.
- `reference/checkout.md` — Payment Links (no-code) and the Checkout Sessions API (hosted vs embedded, params, session object, post-completion reconciliation).
- `reference/payment-element.md` — Elements / Payment Element custom-UI integration (server + client JS, confirm, return handling, `redirect: 'if_required'`, capabilities).
- `reference/refunds-and-sca.md` — Refunds API (partial/full, statuses, timing, refund vs cancel, Stripe Tax reversals) and SCA / 3D Secure (`next_action`, automatic vs manual handling, testing).

Sibling skills: **stripe-suite:integration** (router / foundations) · **stripe-suite:webhooks** (fulfilment & signature verification — required for every payment flow) · **stripe-suite:billing** (subscriptions/invoicing/metering) · **stripe-suite:connect** (marketplace/platform payouts) · **stripe-suite:terminal** (in-person/POS).
