# Refunds & SCA/3D Secure (reference)

Pinned API version: **`2026-06-24.dahlia`**. Companion to `../SKILL.md`. SDK-neutral (raw REST + one-line
cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration**
`../../integration/reference/foundations.md`.

Two independent topics that both hang off the PaymentIntent lifecycle: giving money back (Refunds), and
proving the customer authorized the charge in the first place (SCA / 3DS).

---

## Part 1 — Refunds

### Refund vs cancel — pick the right one

| | Cancel | Refund |
|---|---|---|
| API | `POST /v1/payment_intents/{id}/cancel` | `POST /v1/refunds` |
| Valid when | PI **not yet `succeeded`** (pre-capture, or `processing` for a few async rails) | PI **is `succeeded`** |
| Effect | Releases the authorization hold; no money ever moved | Returns money already captured |
| Fees | Avoids the capture + card-network refund fee entirely | Card-network refund fee may apply |

Once a PaymentIntent is `succeeded`, cancel is impossible — refund is the only way back. Prefer
manual-capture + cancel over automatic-capture + refund whenever you can decide before capture (see
`payment-intents.md`).

### Create a refund

`POST /v1/refunds` — needs **either** `payment_intent` or `charge`.

| Param | Notes |
|---|---|
| `payment_intent` / `charge` | one required — the payment to refund |
| `amount` | optional; omit for a full refund. Integer, smallest currency unit. Capped at the remaining **unrefunded** amount |
| `reason` | `duplicate` \| `fraudulent` \| `requested_by_customer` |
| `refund_application_fee` | Connect only — also refund your platform's application fee proportionally |
| `reverse_transfer` | Connect only — also reverse the associated transfer |
| `metadata` | your own keys |

```bash
curl https://api.stripe.com/v1/refunds -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d payment_intent=pi_xxx \
  -d amount=500
```
Cross-SDK: stripe-node `stripe.refunds.create({...})` · stripe-php `$stripe->refunds->create([...])` ·
stripe-python `stripe.Refund.create(...)`.

### Partial & multiple refunds

- A single `amount` less than the full charge = a partial refund.
- You can issue **multiple** refunds against the same payment; the running total cannot exceed the
  original captured amount.
- Dashboard bulk-refund only supports full refunds — partials must go through the API individually.

### Refund object — `status`

| Status | Meaning |
|---|---|
| `pending` | Still processing |
| `requires_action` | Needs further action — see `next_action` on the refund object |
| `succeeded` | Completed |
| `failed` | Failed — inspect `failure_reason` |
| `canceled` | Canceled |

`failure_reason` (when `status=failed`): `lost_or_stolen_card`, `expired_or_canceled_card`,
`charge_for_pending_refund_disputed`, `insufficient_funds`, `declined`, `merchant_request`, `unknown`.
On failure, funds are recredited to your **Stripe balance** (can take up to 30 days) — they don't
silently disappear.

### Timing & reversals

- Standard processing: **5–10 business days** to reach the customer.
- A refund issued **shortly after** the original payment may settle as a **reversal** instead of a
  refund: the original charge simply disappears from the statement (no separate credit line), and on
  IC+ pricing a reversal typically costs less than a refund's network fee. Detect it via
  `refund.destination_details.card.type === 'reversal'`.
- Refunds can only return money to the **original payment method** — no redirecting to a different card
  or bank account.

### Stripe Tax reversals

If sales are recorded via Stripe Tax APIs, a refund must also be recorded as a **tax reversal** — Stripe
Tax does not automatically infer a reversal from a bare Refunds API call outside of a Checkout Session /
Invoice context you've wired to Tax. See `docs.stripe.com/tax/payment-intent/custom#reversals` for the
exact call. (Subscription/invoice refunds are handled by the Billing/Tax integration automatically —
see **stripe-suite:billing**.)

---

## Part 2 — SCA / 3D Secure

### When it's triggered

Strong Customer Authentication (3DS) is **mandatory** under regulation in the EU (PSD2), UK, India,
Japan, and Australia; it's opt-in/fraud-tool elsewhere. Stripe runs it **automatically** for regulated
transactions regardless of whether you request it — you cannot assume it's off just because you didn't
configure it, so every card flow must handle `requires_action`.

### `requires_action` + `next_action`

A confirm that needs authentication returns PaymentIntent `status: 'requires_action'` and a `next_action`
object:

```json
{
  "next_action": {
    "type": "redirect_to_url" | "use_stripe_sdk",
    "redirect_to_url": {
      "url": "https://hooks.stripe.com/...",
      "return_url": "https://example.com/return"
    }
  }
}
```
- `redirect_to_url` — classic redirect-based challenge.
- `use_stripe_sdk` — native SDK-driven challenge (mobile).

### Automatic handling (the default — recommended)

`stripe.confirmPayment({elements, confirmParams: {return_url}})` (Payment Element) or
`stripe.confirmCardPayment(clientSecret, {...})` (legacy Card Element) **drive the challenge for you** —
modal/iframe/redirect as appropriate — and resolve once the customer completes it or abandons. You just
branch on the final `paymentIntent.status`.

### Manual handling (custom UI, no Stripe.js redirect)

1. After confirm, check `paymentIntent.status === 'requires_action'`.
2. Read `next_action.redirect_to_url.url`. Either navigate the browser there, or embed it in an iframe
   (recommended sizes: 250×400, 390×400, 500×600, 600×400, or fullscreen; **do not** set the `sandbox`
   attribute on the iframe in production).
3. On completion, the challenge page redirects to `return_url` — have that page
   `window.top.postMessage('3DS-authentication-complete')` back to the parent.
4. Parent listens for the message, removes the iframe, and calls
   `stripe.retrievePaymentIntent(clientSecret)` to read the final status
   (`succeeded` / `requires_payment_method` on failure / `requires_capture` if manual capture).

If embedding in an iframe, your CSP needs `frame-src 'self' https://js.stripe.com https://hooks.stripe.com;`.

### Testing 3DS

- Card `4000000000003220` — 3DS required, succeeds on completion.
- Card `4000008400000027` — 3DS required (US-issued), succeeds on completion.
- Card `4000000000003055` — 3DS supported but not mandatory (no forced challenge).
- `pm_card_threeDSecure2Required` / `pm_card_threeDSecureRequiredChargeDeclined` /
  `pm_card_threeDSecureOptional` — PaymentMethod-id based, API-level tests that avoid raw PANs (prefer
  these in code). Full matrix: **stripe-suite:integration** `../../integration/reference/testing.md`.

---

## Gotchas

- **Refund ≠ cancel** — refund only works post-`succeeded`; cancel only works pre-`succeeded` (with a
  narrow async-rail exception). Attempting the wrong one returns an error, not a silent no-op.
- **3DS is not opt-in** — don't skip `requires_action` handling because you "didn't turn on 3DS"; the
  regulator/issuer decides, not you.
- **Client secret exposure during manual 3DS handling** — the iframe/redirect flow still relies on
  `client_secret`; the same handling rules apply (HTTPS, never logged).
- **Reversal vs refund fee optics** — a "refund" that settles as a reversal shows nothing on the
  customer's statement; don't be surprised by support tickets asking where the separate credit is.

---

## Sources

- https://docs.stripe.com/api/refunds/create
- https://docs.stripe.com/api/refunds/object
- https://docs.stripe.com/refunds
- https://docs.stripe.com/payments/3d-secure
- https://docs.stripe.com/payments/3d-secure/authentication-flow
- https://docs.stripe.com/payments/3d-secure/strong-customer-authentication-exemptions
- https://docs.stripe.com/api/payment_intents/cancel
- https://docs.stripe.com/tax/payment-intent/custom
