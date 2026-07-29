# Checkout — Payment Links & Checkout Sessions (reference)

Pinned API version: **`2026-06-24.dahlia`**. Companion to `../SKILL.md`. SDK-neutral (raw REST + one-line
cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration**
`../../integration/reference/foundations.md`.

Two routes covered here — both create/manage a PaymentIntent (or Subscription, in `mode=subscription`)
for you:

1. **Payment Links** — no-code, a hosted URL you generate once in the Dashboard (or via API) and reuse.
2. **Checkout Sessions** — the low-code API behind Payment Links, and Stripe's recommended default for
   any online checkout you trigger from your own server.

---

## 1. Payment Links

- Dashboard: **Payment Links → +New**, or API `POST /v1/payment_links` with `line_items[]` (Price IDs) —
  no server code required for the simple case.
- Each **purchase** through a Payment Link generates its own Checkout Session under the hood; the link
  itself is reusable indefinitely (or until deactivated).
- Good fit: quick sell, donation button, invoice-style one-off charge, no dev resources available.
- Once you need dynamic amounts, per-customer data, or programmatic control over `success_url` per
  purchase — move to Checkout Sessions.

---

## 2. Checkout Sessions

`POST /v1/checkout/sessions` — created server-side, one session per checkout attempt.

### Required / conditionally-required params

| Param | Notes |
|---|---|
| `mode` | **required** — `payment` (one-time), `subscription` (recurring), `setup` (save a payment method for later, no charge now) |
| `line_items` | **required** for `payment`/`subscription` mode — array of `{price, quantity}` (or `price_data` for on-the-fly pricing). Max 100 items in `payment` mode; max 20 recurring + 20 one-time in `subscription` mode |
| `currency` | required in `setup` mode only when `payment_method_types` is unset |
| `success_url` / `cancel_url` | hosted-page flow only — not allowed with `ui_mode=embedded_page` or `custom` (use `return_url` instead) |

```bash
curl https://api.stripe.com/v1/checkout/sessions \
  -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d "line_items[0][price]=price_xxx" \
  -d "line_items[0][quantity]=2" \
  -d mode=payment \
  -d "success_url=https://example.com/success?session_id={CHECKOUT_SESSION_ID}" \
  -d "cancel_url=https://example.com/cancel" \
  -d "automatic_tax[enabled]=true"
```
Cross-SDK: stripe-node `stripe.checkout.sessions.create({...})` · stripe-php
`$stripe->checkout->sessions->create([...])` · stripe-python `stripe.checkout.Session.create(...)`.
Response includes `session.url` — redirect the browser to it (hosted) or return `session.client_secret`
(embedded).

### `ui_mode` — the three deployment shapes

| `ui_mode` | Shape | Redirect params |
|---|---|---|
| `hosted_page` (default) | Full-page redirect to a Stripe-hosted checkout page | `success_url`, `cancel_url` |
| `embedded_page` | Checkout mounted as an iframe inside your own page/layout via `checkout.js` | `return_url` (with `{CHECKOUT_SESSION_ID}` placeholder) |
| `custom` | Fully custom UI built from Checkout Elements (max control, most code) | `return_url` |

**Hosted:** `res.redirect(303, session.url)` after creation — Stripe owns the whole page.

**Embedded** (`ui_mode: 'embedded_page'`): return `session.client_secret` to the client; mount into a
container:
```js
const checkout = await stripe.initEmbeddedCheckout({ fetchClientSecret /* returns clientSecret */ });
checkout.mount('#checkout');
```
Use `return_url` (not `success_url`/`cancel_url`) — Stripe appends `?session_id={CHECKOUT_SESSION_ID}` to
it after the payment attempt (success or failure); your return page re-fetches the session server-side to
check `status`.

### Other notable create params

- `customer` / `customer_email` / `customer_creation` (`always` | `if_required`) — control Customer
  object reuse/creation.
- `client_reference_id` — your own order/cart id for reconciliation (max 200 chars); echoed back on the
  session and in the webhook payload.
- `payment_intent_data` — subset of PaymentIntent fields applied to the underlying intent in `payment`
  mode: `capture_method` (`automatic` | `automatic_async` | `manual`), `setup_future_usage`,
  `metadata`, `application_fee_amount`, `statement_descriptor`.
- `automatic_tax[enabled]` — Stripe Tax on this session.
- `allow_promotion_codes`, `discounts[]` — coupons/promo codes.
- `expires_at` — 30 min to 24h from creation (default 24h).
- `metadata` — free-form key/values, round-tripped onto the session (and PaymentIntent if you also set
  it there).

### Session object — key fields for fulfilment

| Field | Values | Meaning |
|---|---|---|
| `status` | `open` \| `complete` \| `expired` | Session lifecycle |
| `payment_status` | `paid` \| `unpaid` \| `no_payment_required` | Whether money actually moved — check this, not just `status` |
| `payment_intent` | `pi_...` (expandable) | Underlying PaymentIntent in `payment` mode. You cannot confirm/cancel it directly — `expire` the **session** instead |
| `subscription` | `sub_...` (expandable) | Created Subscription in `subscription` mode |
| `client_reference_id` | your string | Round-tripped for reconciliation |

`no_payment_required` covers `setup` mode and $0-total orders (e.g. 100%-off coupon) — still a valid
completion, just nothing to capture.

### Fulfilment — `checkout.session.completed`

Fulfil from the **webhook**, never the client redirect alone (customer can close the tab before your
client code runs):

```js
if (event.type === 'checkout.session.completed') {
  const session = event.data.object;
  if (session.payment_status === 'paid') {
    // fulfil — look up your order via session.client_reference_id or session.metadata
  }
  // payment_status === 'unpaid' here means an async payment method is still settling — wait for
  // checkout.session.async_payment_succeeded / async_payment_failed instead of fulfilling now.
}
```

- **Delayed/async payment methods** (e.g. some bank debits): `checkout.session.completed` fires with
  `payment_status: 'unpaid'`; the eventual outcome arrives on
  `checkout.session.async_payment_succeeded` or `checkout.session.async_payment_failed`. Handle both if
  you accept async methods.
- **Idempotency on your side:** your handler may be called more than once for the same session (retries)
  — fulfil **exactly once per session id** (store a processed-sessions record, or make fulfilment
  naturally idempotent).
- Full webhook mechanics (signature verification, retries, event types) — **stripe-suite:webhooks**.

---

## Gotchas

- `cancel_url` / `success_url` are **rejected** once `ui_mode` is `embedded_page` or `custom` — use
  `return_url` for both.
- Checking `status === 'complete'` is not enough for `payment` mode — also check
  `payment_status === 'paid'` before shipping/provisioning.
- A Payment Link's underlying Checkout Session is created **per purchase attempt** — don't assume one
  session id per link.
- `expires_at` defaults to 24h; sessions **cannot be un-expired** — create a new one for a retried
  checkout past expiry (or use `after_expiration.recovery` to offer a recovery link).

---

## Sources

- https://docs.stripe.com/checkout/quickstart
- https://docs.stripe.com/api/checkout/sessions/create
- https://docs.stripe.com/api/checkout/sessions/object
- https://docs.stripe.com/checkout/embedded/quickstart
- https://docs.stripe.com/checkout/fulfillment
- https://docs.stripe.com/payment-links
- https://docs.stripe.com/api/events/types
