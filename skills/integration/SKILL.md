---
name: integration
description: Use this FIRST for ANY Stripe integration to pick the right approach before writing code. Router that classifies the ask (accept a one-time payment, subscriptions/recurring/invoicing, in-person/POS, marketplace/platform payouts, fraud/identity/bank-linking) and routes to the correct sibling skill and integration surface (Payment Links, Checkout, Elements, mobile/Terminal SDKs). Triggers — "Stripe", "accept a payment", "PaymentIntent", "checkout", "subscription/recurring/plan/trial/metered billing", "invoice", "marketplace/platform/Connect/split funds/payout", "Terminal/card reader/POS/Tap to Pay", "webhook/Stripe-Signature", "test cards/Stripe CLI", "publishable/secret/restricted key", "idempotency key". API version pinned 2026-06-24.dahlia.
model: sonnet
---

# Stripe Integration (router)

Entry point for every Stripe task. **Classify the need, then route.** Do not implement a full flow from this file — it names the canonical objects and hands off to the specialised sibling skill. The shared foundations (auth, idempotency, money, errors, CLI, testing) apply to every route and live in `reference/`.

**Pinned Stripe API version: `2026-06-24.dahlia`** (major release "Dahlia"). Override per request with the `Stripe-Version` header; each webhook endpoint pins its own version at creation. See `reference/foundations.md`.

All examples below are SDK-neutral (raw REST + a one-line cross-SDK note). Nothing here is framework-specific.

---

## When to use / decision tree

Two questions, in order: **(1) WHAT is being built** → picks the product + sibling skill. **(2) HOW is it surfaced** → picks the UI/integration surface.

### Step 1 — WHAT (classify the product)

| The ask is about… | Product family | Route to |
|---|---|---|
| Accept a one-time / on-demand payment for **your own** business | Payments (PaymentIntent) | **stripe-suite:payments** |
| Recurring charges, subscriptions, plans/tiers, trials, renewals, metered/usage-based, automated invoicing | Billing | **stripe-suite:billing** |
| In-person / point-of-sale, physical card reader, Tap to Pay | Terminal | **stripe-suite:terminal** |
| Platform/marketplace: pay out to or split funds among **other** parties (multiple sellers/vendors) | Connect | **stripe-suite:connect** |
| Receive & react to account events (fulfilment, async payment updates) | Webhooks | **stripe-suite:webhooks** |
| Verify **who a user is** (KYC/identity), not payment-shaped | Identity | (dedicated skill / docs.stripe.com/identity) |
| Link a bank account (ACH / bank-based methods / financial data) | Financial Connections | (docs.stripe.com/financial-connections) |
| Issue cards, hold/move money as a platform, lending | Issuing / Treasury / Capital | (Money-management docs) |

Notes:
- **Radar** (fraud) is on by default on top of Payments — tunable, not a separate integration decision.
- **Tax** layers onto Billing/Payments/Checkout; not a standalone accept-money route.
- If the ask mentions "recurring / subscription / plan / trial / invoice / usage-based" → route to **stripe-suite:billing**, not raw PaymentIntents.
- If the ask mentions "platform / marketplace / multiple sellers / split funds / payout to third parties" → route to **stripe-suite:connect**. Terminal is Connect-compatible (a platform's connected accounts can each take in-person payments).

### Step 2 — HOW (pick the integration surface)

Control-vs-speed tradeoff. Applies mainly to Payments/Billing routes.

| Surface | Best for | Code required |
|---|---|---|
| **Payment Links** | No-code, shareable payment URL | None |
| **Checkout** | Fast online checkout, Stripe-hosted or embedded | Minimal (create a Checkout Session server-side) |
| **Elements + PaymentIntents API** | Full UI control, custom checkout | Most |
| **Mobile SDKs** (iOS / Android / React Native) | Native in-app payment | SDK-level |
| **Terminal SDKs** (JS / iOS / Android / React Native) | In-person / POS | SDK + reader hardware |

Guidance: start from the use case → pick surface by control-vs-speed → let **dynamic payment methods** choose which methods to show (automatic across Elements / Checkout / Payment Links / Hosted Invoice Page — no manual per-method logic) → optionally add **Link** for faster repeat checkout.

> **Relation to Stripe's first-party skills** (`npx skills add https://docs.stripe.com`, or auto-updating via `claude plugin install stripe@claude-plugins-official`) — a *complementary layer, not a substitute*. Stripe's `stripe-best-practices` is prose "which API / what to avoid" decision guidance (near-zero runnable code, `references/{payments,connect,billing,security,tax,treasury}.md`), Stripe-maintained and kept current; **this** suite is code-forward how-to (REST + cross-SDK), version-pinned, and deeper on **Terminal** and **Webhooks** (the official bundle has no Terminal skill and only shallow webhook-signature coverage). Reach for the official bundle for the two things this suite intentionally doesn't cover — **Stripe Tax** (their `tax.md` is deep) and **API-version upgrades** (their `upgrade-stripe` skill) — and as a currency cross-check when the API moves. Its `stripe-directory` / `stripe-projects` skills are unrelated products (agentic-commerce discovery / infra provisioning), not integration guidance. Note: their `stripe-best-practices` triggers on every "Stripe" ask and would compete with this router — installing both needs trigger dedup.

---

## Canonical flow — the routing procedure

1. **Read the ask against Step 1.** Name the product family and the sibling skill. If it spans two (e.g. subscriptions billed to a marketplace's sellers), name both and lead with the money-shape (Billing) then the party-shape (Connect).
2. **Pick the surface (Step 2).** Default to Checkout for speed unless the ask needs custom UI (Elements) or is native/in-person (mobile/Terminal SDKs).
3. **Confirm the foundations apply** (`reference/foundations.md`): correct key type + mode, API version pin, idempotency on writes, amounts in the smallest currency unit, error branching on `type`/`code`.
4. **Hand off** to the sibling skill for the object-level flow. Every payment-bearing route also needs **stripe-suite:webhooks** for fulfilment.

### Reference route — one-time payment (PaymentIntents)

The default when Step 1 = Payments. Full detail lives in **stripe-suite:payments**; the shape:

1. **Server: create the PaymentIntent** — set `amount` **server-side** (never trust a client-supplied amount).
   ```bash
   curl https://api.stripe.com/v1/payment_intents \
     -u sk_test_...: \
     -H "Idempotency-Key: <uuid-v4>" \
     -d amount=1099 \
     -d currency=usd \
     -d "automatic_payment_methods[enabled]=true"
   ```
   Cross-SDK: stripe-php `$stripe->paymentIntents->create([...])` · stripe-node `stripe.paymentIntents.create({...})` · stripe-python `stripe.PaymentIntent.create(...)`.
2. **Server → client: return `client_secret`** (safe client-side; the secret key never leaves the server).
3. **Client: confirm** with Stripe.js / an SDK, passing a `return_url`:
   ```js
   const {error} = await stripe.confirmPayment({
     elements,
     confirmParams: { return_url: 'https://example.com/order/123/complete' },
   });
   ```
4. **Fulfil on the webhook**, not on the client redirect — see **stripe-suite:webhooks**.

**Status lifecycle:** `requires_payment_method` → `requires_confirmation` → `requires_action` (e.g. 3DS) → `processing` → `requires_capture` (manual-capture flows) → `succeeded` / `canceled`.

**Key webhook events (name them, verify in stripe-suite:webhooks):** `payment_intent.succeeded` (fulfil) · `payment_intent.processing` (async method, e.g. bank transfer — show pending) · `payment_intent.payment_failed` (prompt retry).

> `Charge` still exists but is legacy — modern flows use `PaymentIntent`. Do not present `Charge` as the canonical object.

---

## Key objects & fields (foundations recap)

- **Keys:** `pk_` publishable (client-side) · `sk_` secret (server-side, full access) · `rk_` restricted (server-side, scoped — recommended default for new integrations). Each is test (`_test_`) or live (`_live_`); never mix modes in one request.
- **API version:** header `Stripe-Version: 2026-06-24.dahlia`. Major releases (named) carry breaking changes; monthly releases under a major are backward-compatible.
- **Idempotency:** `Idempotency-Key: <random ≤255 chars>` on POST writes; first response cached & replayed for 24h+.
- **Money:** integer in smallest currency unit. Zero-decimal: JPY, KRW. ×100-multiple special cases: ISK, UGX. HUF/TWD are zero-decimal for **payouts** only.
- **Errors:** branch on `error.type` (`card_error` / `invalid_request_error` / `idempotency_error` / `api_error`) and `error.code` — never on `message` text or HTTP status alone.

Full tables: `reference/foundations.md`. Object vocabulary per product: `reference/glossary.md`.

---

## Gotchas

- **Set `amount` server-side.** A client-supplied amount lets a malicious caller set their own price.
- **Fulfil on the webhook, not the client redirect.** The redirect can be dropped; the webhook is the source of truth (`stripe-suite:webhooks`).
- **Webhook version pin is independent** of your SDK/API pin — an endpoint created on an older version may deliver differently shaped events.
- **Don't route recurring asks to raw PaymentIntents.** "Subscription / trial / metered / invoice" → **stripe-suite:billing**.
- **Mode discipline:** test keys hit simulated networks (no real money); never send live keys client-side; never use real card numbers in test mode.
- **Legacy `Charge`** — don't build new flows on it.

---

## Testing

- Use test-mode keys (`sk_test_` / `pk_test_` / `rk_test_`) in a Dashboard sandbox; no real funds move.
- Quick cards (any future expiry, any CVC): Visa success `4242424242424242` · generic decline `4000000000000002` · 3DS-required-then-succeeds `4000000000003220`.
- Local webhooks: `stripe listen --forward-to localhost:4242/webhooks` then `stripe trigger payment_intent.succeeded`.
- Full test-card matrix, 3DS PaymentMethod IDs, and test-vs-live rules: `reference/testing.md`. CLI commands: `reference/stripe-cli.md`.

---

## Security checklist

- [ ] Secret/restricted keys live **server-side only** — env vars / secret vault, never in source control or client bundles.
- [ ] Prefer a **restricted key (`rk_`)** scoped to the resources this integration needs.
- [ ] Ship **test mode** first; separate test/live keys per environment.
- [ ] **Idempotency-Key** on every state-mutating POST (retries after timeouts).
- [ ] **Amounts computed server-side**, validated against your catalogue.
- [ ] **Webhook signature verification** on every endpoint (`Stripe-Signature`), via the SDK helper — see **stripe-suite:webhooks**.
- [ ] Return the PaymentIntent **`client_secret`** to the client, never the secret key.
- [ ] Surface `error.message` to users but drive logic off `error.type` / `error.code`.

---

## Reference

- `reference/foundations.md` — API version pinning, key types & auth, idempotency, money/amount model, error taxonomy (the cross-cutting rules for every route).
- `reference/stripe-cli.md` — Stripe CLI essentials (login, listen, trigger) for local development and webhook testing.
- `reference/testing.md` — test vs live mode, test-card matrix, 3DS test cards & PaymentMethod IDs, testing best practices.
- `reference/glossary.md` — object vocabulary per product family (Payments, Billing, Connect, Terminal, Webhooks) with routing pointers.

Sibling skills: **stripe-suite:payments** (one-time/PaymentIntents) · **stripe-suite:billing** (subscriptions/invoicing/metering) · **stripe-suite:connect** (marketplace/platform payouts) · **stripe-suite:terminal** (in-person/POS) · **stripe-suite:webhooks** (event handling & signature verification).
