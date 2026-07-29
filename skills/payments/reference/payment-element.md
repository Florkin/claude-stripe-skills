# Payment Element / Elements — custom-UI integration (reference)

Pinned API version: **`2026-06-24.dahlia`**. Companion to `../SKILL.md`. SDK-neutral (raw REST + one-line
cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration**
`../../integration/reference/foundations.md`.

Payment Element is a prebuilt UI component (100+ payment methods, localization, Link autofill, mandate
text handled for you) that you mount into **your own** page layout — the middle ground between a fully
hosted Checkout Session and hand-rolling a card form. It can run on top of either the Checkout Sessions
API (`ui_mode: 'embedded_page'`, covered in `checkout.md`) or directly on the **PaymentIntents
API**, which is what this file covers.

---

## 1. Server: create the PaymentIntent

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d amount=1099 \
  -d currency=usd \
  -d "automatic_payment_methods[enabled]=true"
```
Cross-SDK: stripe-node `stripe.paymentIntents.create({...})` · stripe-php
`$stripe->paymentIntents->create([...])` · stripe-python `stripe.PaymentIntent.create(...)`.

Return **`client_secret`** to the client over your own authenticated endpoint — never the secret key.
`automatic_payment_methods[enabled]=true` lets Stripe choose which methods to surface in the Element
based on the PaymentIntent's currency/amount and your Dashboard settings, instead of hardcoding
`payment_method_types[]`.

---

## 2. Client: load Stripe.js and initialize Elements

```html
<script src="https://js.stripe.com/dahlia/stripe.js"></script>
```
```js
const stripe = Stripe('pk_test_...');

const elements = stripe.elements({
  clientSecret: '{{CLIENT_SECRET}}',
  appearance: { /* Appearance API — theme, variables, rules; see below */ },
});

const paymentElement = elements.create('payment', { layout: 'accordion' /* or 'tabs' */ });
paymentElement.mount('#payment-element');
```
React equivalent: wrap the tree in `<Elements stripe={stripePromise} options={{clientSecret, appearance}}>`
from `@stripe/react-stripe-js`, then render `<PaymentElement />` inside a `useStripe()`/`useElements()`
form component.

### Appearance API

`appearance` is a themeable object (`theme: 'stripe' | 'night' | 'flat'`, plus `variables` for colors/
fonts/border-radius and `rules` for per-part CSS-like overrides) — lets the Element match your brand
without hand-styling each payment method's sub-form. Passed once at `elements` creation; update later
with `elements.update({ appearance })`.

---

## 3. Client: confirm the payment

```js
const form = document.getElementById('payment-form');
form.addEventListener('submit', async (event) => {
  event.preventDefault();
  const { error } = await stripe.confirmPayment({
    elements,
    confirmParams: {
      return_url: 'https://example.com/order/123/complete',
    },
  });
  // Reaching here means an immediate error (e.g. validation) — show error.message.
  // On success the customer is redirected to return_url; your code after this line does not run.
});
```

- **`return_url` is required** — it's where redirect-based methods (3DS challenge, many local payment
  methods) send the customer back. Stripe appends `payment_intent` and `payment_intent_client_secret`
  query params to it.
- **`redirect: 'if_required'`** — only redirect when the chosen payment method actually needs it (e.g.
  skip the round-trip for a card that completes inline); good for SPA flows that want to stay in-page on
  the common path:
  ```js
  const { error, paymentIntent } = await stripe.confirmPayment({
    elements,
    confirmParams: { return_url: '...' },
    redirect: 'if_required',
  });
  if (!error) { /* inspect paymentIntent.status directly, no navigation happened */ }
  ```

---

## 4. Handling the return page

```js
const clientSecret = new URLSearchParams(window.location.search)
  .get('payment_intent_client_secret');

stripe.retrievePaymentIntent(clientSecret).then(({ paymentIntent }) => {
  switch (paymentIntent.status) {
    case 'succeeded':
      message = 'Success! Payment received.'; break;
    case 'processing':
      message = "Payment processing — we'll update you when it completes."; break;
    case 'requires_payment_method':
      message = 'Payment failed. Please try another payment method.'; break;
    default:
      message = 'Something went wrong.';
  }
});
```
Full status semantics: `payment-intents.md`. **Do not fulfil from this page** — it's UX
messaging only; fulfil from the server-side `payment_intent.succeeded` webhook (**stripe-suite:webhooks**).

---

## Manual `next_action` handling (custom / no-redirect UIs)

Stripe.js handles `requires_action` automatically inside `confirmPayment`. If you need to intercept it
yourself (e.g. custom in-page modal instead of a redirect), see the 3DS-specific flow in
`refunds-and-sca.md`.

---

## Gotchas

- **`client_secret` scope.** It authorizes confirming/retrieving *that one* PaymentIntent client-side —
  treat it like a bearer credential: HTTPS only, never logged, never put in a URL, never sent to
  third parties.
- **Card-only vs `automatic_payment_methods`.** Hardcoding `payment_method_types: ['card']` disables
  Stripe's dynamic method selection (Link, wallets, BNPL, local methods) — prefer
  `automatic_payment_methods[enabled]=true` unless you have a reason to restrict methods.
  `automatic_payment_methods[allow_redirects]` can further restrict to `'never'` if you cannot support
  any redirect-based method at all.
- **One Element instance per `clientSecret`.** Re-creating the PaymentIntent (rather than reusing the
  existing one) after an abandoned attempt orphans the first intent — retrieve and reuse instead.
- **`return_url` must be reachable and same-origin-safe** — Stripe validates it's a well-formed absolute
  HTTPS URL in live mode.

---

## Sources

- https://docs.stripe.com/payments/accept-a-payment?payment-ui=elements&api-integration=paymentintents
- https://docs.stripe.com/payments/elements
- https://docs.stripe.com/elements/appearance-api
- https://docs.stripe.com/payments/paymentintents/lifecycle
- https://docs.stripe.com/js/payment_intents/confirm_payment
