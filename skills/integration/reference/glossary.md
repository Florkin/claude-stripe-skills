# Object glossary by product family

Object vocabulary the router needs to hand off cleanly. Object-level flows live in the sibling skills. Pinned API version context: `2026-06-24.dahlia`.

## Payments (route: stripe-suite:payments)

- **PaymentIntent** — the modern object tracking a payment's lifecycle: `requires_payment_method` → `requires_confirmation` → `requires_action` (e.g. 3DS) → `processing` → `requires_capture` (manual-capture flows) → `succeeded` / `canceled`.
- **client_secret** — returned from a PaymentIntent; safe to send to the client to confirm the payment. Never exposes the secret key.
- **PaymentMethod** — a customer's payment instrument (card, bank, wallet). Prefer PaymentMethod objects over raw card numbers (PCI scope).
- **automatic_payment_methods** — server-side flag that lets Stripe show eligible methods dynamically (no manual per-method logic).
- **Charge** — legacy object. Still exists but modern flows use PaymentIntent; do not treat Charge as canonical.
- Key webhook events: `payment_intent.succeeded`, `payment_intent.processing`, `payment_intent.payment_failed`.

## Billing (route: stripe-suite:billing)

Route here for recurring charges, subscriptions, plans/tiers, trials/renewals, usage-based/metered billing, or automated invoicing.

- **Product** — the thing sold.
- **Price** — a specific pricing model on a Product (flat-rate, per-user, tiered, usage-based, multi-currency).
- **Customer** — the billed party.
- **Subscription** — the recurring relationship binding a Customer + Price.
- **Invoice** — generated automatically per billing cycle, or manually.

> UNVERIFIED: usage-based/metered billing surfaced only a passing mention of a "Metronome" integration path; verify meter-specific endpoints (`docs.stripe.com/billing/subscriptions/usage-based` / meters API) in the stripe-suite:billing skill before documenting API details.
> Getting-started paths: `docs.stripe.com/billing/quickstart`, or no-code subscriptions `docs.stripe.com/no-code/subscriptions`.

## Connect (route: stripe-suite:connect)

Route here for platforms/marketplaces paying out to or splitting funds with other parties (not just accepting money for the caller's own business).

- **Account** — a connected account. The fetched docs describe the newer **Accounts v2 API / controller-based model** (unifying identity across configurations like "merchant" or "customer").
- **Transfer** — moving funds to a connected account / payout.
- **Application Fee** — the platform's cut of a transaction.
- Terminal is Connect-compatible: a platform's connected accounts can each accept in-person payments.

> UNVERIFIED: classic account-type terminology (Standard / Express / Custom) was NOT present on the fetched Connect page — only the Accounts v2 / controller model. Re-fetch a Connect account-types page before writing account-type-specific guidance.

## Terminal (route: stripe-suite:terminal)

Point-of-sale / physical card readers.

- **Reader** — a physical or virtual device.
- **ConnectionToken** — secure handshake between your app and a reader.
- **PaymentIntent** with **`capture_method`** — controls auth-then-capture vs immediate capture.
- Hardware/integration options: physical readers, Tap to Pay on iPhone/Android (SDK-driven, no extra hardware), Smart Readers (Android POS app), third-party POS/gateway no-code integration.
- SDKs: JavaScript, iOS, Android, React Native.
- Flow: choose reader/approach → quickstart → implement capture → handle refunds.

## Webhooks (route: stripe-suite:webhooks)

- **Webhook endpoint** — an HTTPS URL you register (Dashboard or API) that receives POST requests for account events. Each endpoint pins its own Stripe API version at creation time.
- **Event object** — `{ id: "evt_...", type: "payment_intent.succeeded", data: { object: {...} }, ... }`.
- **Stripe-Signature** header — carries `t=` (timestamp) and `v1=` (HMAC-SHA256 signature). Verify via the official SDK helper (e.g. `Stripe::Webhook.construct_event(payload, sig_header, endpoint_secret)`) rather than hand-rolling HMAC.
- Delivery semantics: fire-and-forget POST with automatic retries; events are **not** guaranteed in order — handle each independently and **dedupe via event `id`**. Respond `2xx` fast; defer heavy work to a background job/queue.

> UNVERIFIED (confirm in stripe-suite:webhooks): retry window duration (a "3 days in production" figure was uncorroborated); an event-object `context` field for org-level events. Re-verify both directly against `docs.stripe.com/webhooks`.

## Sources

- https://docs.stripe.com/products
- https://docs.stripe.com/payments
- https://docs.stripe.com/payments/accept-a-payment
- https://docs.stripe.com/payments/payment-intents
- https://docs.stripe.com/payments/payment-methods
- https://docs.stripe.com/billing
- https://docs.stripe.com/connect
- https://docs.stripe.com/terminal
- https://docs.stripe.com/terminal/features/connect
- https://docs.stripe.com/webhooks
