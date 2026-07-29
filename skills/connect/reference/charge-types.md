# Connect — Charge Types (reference)

Pinned API version: **`2026-06-24.dahlia`**. Companion to `../SKILL.md`. SDK-neutral (raw REST +
one-line cross-SDK note). Amounts are integer **minor units** (see stripe-suite:integration shared foundations
§3) — `amount`, `application_fee_amount`, and `transfer_data[amount]` all obey the zero-decimal-currency
rules identically.

The three patterns turn on two questions: **does the end customer transact directly with the connected
account (Direct) or with the platform (Destination / Separate)?** and **does the platform need to split
one payment across N recipients or decouple fund-movement timing (Separate)?**

---

## 1. Direct charges

- PaymentIntent/Charge is created **on the connected account** via header
  `Stripe-Account: {{ACCT_ID}}`. Funds land on the connected account; the platform optionally takes a cut
  with `application_fee_amount`.
- Requires the connected account to have the `card_payments` capability **active**.
- Liability: the connected account is the merchant of record — disputes/refunds debit it by default.

```
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_...: \
  -H "Stripe-Account: {{ACCT_ID}}" \
  -d amount=1000 -d currency=usd \
  -d "automatic_payment_methods[enabled]=true" \
  -d application_fee_amount=123
```
Cross-SDK (the `Stripe-Account` header is a request-option, not a body param):
stripe-php `$stripe->paymentIntents->create([...], ['stripe_account' => $acct])`;
stripe-node `stripe.paymentIntents.create({...}, { stripeAccount: acct })`;
stripe-python `stripe.PaymentIntent.create(..., stripe_account=acct)`.

**Refunds do NOT auto-refund the platform's application fee** — pass `refund_application_fee=true`:
```
curl https://api.stripe.com/v1/refunds -u sk_test_...: \
  -H "Stripe-Account: {{ACCT_ID}}" \
  -d "charge={{CHARGE_ID}}" -d refund_application_fee=true
```

**Visibility:** the PaymentIntent object lives on the **connected account**, not the platform — you must
always query with the `Stripe-Account` header to see it. This limits third-party integration (analytics)
visibility.

**Best when:** connected accounts are experienced sellers with their own customer relationship, and Stripe
fees should mostly land on them (e.g. Standard accounts; SaaS platforms selling on behalf of independent
merchants). Direct charges are the **recommended/typical** pattern for Standard accounts.
(**UNVERIFIED:** the stronger claim that Standard accounts support *direct charges only* was **not
confirmed** — neither `docs.stripe.com/connect/charges` nor `docs.stripe.com/connect/standard-accounts`
states such a restriction, and `integration-recommendations` now labels Standard/Express/Custom as
**legacy/deprecated** in favour of Accounts v1/v2. Do not present the restriction as fact.)

---

## 2. Destination charges

- PaymentIntent/Charge is created **on the platform**; funds are automatically transferred to **one**
  connected account via `transfer_data`.

```
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_...: \
  -d amount=1000 -d currency=usd \
  -d "automatic_payment_methods[enabled]=true" \
  -d application_fee_amount=123 \
  -d "transfer_data[destination]={{ACCT_ID}}"
```
Cross-SDK: stripe-node `stripe.paymentIntents.create({ amount, currency, application_fee_amount,
transfer_data: { destination } })`; stripe-php equivalent array.

- **Two ways to take your cut:**
  - `application_fee_amount=123` — full amount transferred, your fee reversed back to the platform. The
    connected account **can see** both the total and your commission.
  - `transfer_data[amount]=877` — transfer an explicit amount; whatever remains stays with the platform.
    The connected account **cannot see** the full original charge amount.
- Optional `on_behalf_of={{ACCT_ID}}` makes the connected account the settlement/merchant-of-record
  entity (affects cross-border settlement + statement descriptor); when combined with
  `transfer_data[destination]` the two IDs are typically the same account.

**Fee math example** (on a $10 charge with `application_fee_amount=123`): the full $10 transfers as a
pending balance to the connected account; $1.23 is reversed to the platform as the application fee; ~$0.59
Stripe processing fee is deducted from the platform's cut → **platform nets ~$0.64**.

**Liability:** the platform pays Stripe's processing fee on the full amount and is liable for
refunds/disputes by default; the platform recovers funds by **reversing the transfer**.

**Best when:** the platform is the customer-facing merchant of record and mediates a single
connected-account transaction (e.g. ride-share-type flows), with the recipient known at charge time.

---

## 3. Separate charges and transfers

- Charge/PaymentIntent is created on the platform normally (no `transfer_data`), then fund movement is a
  **separate, decoupled** `POST /v1/transfers` call — repeatable for multiple recipients or later timing.

```
# 1. Charge on the platform
curl https://api.stripe.com/v1/payment_intents -u sk_test_...: \
  -d amount=1000 -d currency=usd -d payment_method=pm_card_visa

# 2. Transfer funds to a connected account (repeat per recipient / later)
curl https://api.stripe.com/v1/transfers -u sk_test_...: \
  -d amount=700 -d currency=usd \
  -d destination=acct_1234567890 \
  -d source_transaction=pi_1234567890 \
  -d transfer_group=group_12345
```
Cross-SDK: stripe-node `stripe.transfers.create({ amount, currency, destination, source_transaction,
transfer_group })`; stripe-php `$stripe->transfers->create([...])`; stripe-python `stripe.Transfer.create(...)`.

- **Key params:**
  - `destination` — connected account id.
  - `amount` / `currency` — how much to move.
  - `source_transaction` — ties the transfer to the originating charge/PI, for reconciliation and to
    ensure funds are available.
  - `transfer_group` — a freeform string bucketing all transfers related to one payment/order under a
    shared group.
- **Fee handling:** the platform pays Stripe's processing fees; deduct your commission simply by
  transferring **less than the full charge amount** — the "fee" is just the delta not transferred (no
  `application_fee_amount` object involved in the basic case).
- **Liability:** the platform is liable for the charge (refunds/disputes debit the platform); claw back
  with **transfer reversals**.

**Best when:** splitting one payment across multiple connected accounts (e.g. a delivery marketplace:
restaurant + driver), transferring before the destination account is even known at charge time, or moving
amounts that don't map 1:1 to a single charge.

---

## 4. Decision matrix

| Type | Use when | Disputes/refunds liable | Fee-payer flexibility |
|---|---|---|---|
| **Direct** | Connected account is the merchant customers recognize | Connected account | Configurable |
| **Destination** | Platform mediates, single known recipient at charge time | Platform (can reverse transfer) | Platform typically pays Stripe fee |
| **Separate** | Multi-recipient split, or recipient unknown at charge time | Platform | Platform pays Stripe fee |

**Account-type allowances — UNVERIFIED, treat as directional only:** the commonly repeated mapping
("Standard → direct only; Express & Custom → destination, separate, or direct") could **not** be
confirmed on any fetched primary page. `docs.stripe.com/connect/charges` describes all three topologies
without tying them to legacy account types. **Confirmed** (https://docs.stripe.com/connect/integration-recommendations):
legacy connected account types are deprecated and steer new integrations to Accounts v2/v1 with
controller properties instead of account "types" — the page states: "Anciens types de compte connecté
(Standard, Express et Custom) : (obsolète) les anciens types de compte prennent en charge des
configurations limitées et peuvent avoir des comportements de frais complexes", and recommends that
anyone already using legacy connected account types replace them with Accounts v2 or Accounts v1 ("nous
vous recommandons de les remplacer par des Accounts v2 ou des Accounts v1"). This confirms the
legacy/deprecated framing but does **not** confirm the specific direct/destination/separate mapping
above — verify against the controller-property model before designing around the legacy mapping.

**Regional — confirmed:** destination charges and separate charges/transfers each support cross-border
fund flows between platform and connected account **only in certain regions**; outside those regions the
platform and the connected account must be located in the same region unless `on_behalf_of` is used.
Per https://docs.stripe.com/connect/charges (stated once per charge type, same wording both times):
"Les paiements indirects prennent en charge les flux de fonds interrégionaux entre les plateformes et
les comptes connectés uniquement dans certaines régions. Dans les autres régions, la plateforme et le
compte connecté doivent être situés dans la même région, sauf en cas d'utilisation de `on_behalf_of`."
(≈ "Destination charges support cross-border fund flows between platforms and connected accounts only in
certain regions. In other regions, the platform and the connected account must be located in the same
region, unless `on_behalf_of` is used." — the separate-charges-and-transfers section repeats the same
sentence structure.) **Still UNVERIFIED:** which specific regions/corridors are covered — no
region-by-region table was found on that page; check it before assuming worldwide support for any
particular corridor.

---

## Sources

- https://docs.stripe.com/connect/charges
- https://docs.stripe.com/connect/direct-charges
- https://docs.stripe.com/connect/destination-charges
- https://docs.stripe.com/connect/separate-charges-and-transfers
- https://docs.stripe.com/connect/marketplace/tasks/accept-payment/separate-charges-and-transfers
- https://docs.stripe.com/connect/integration-recommendations
- https://docs.stripe.com/connect/standard-accounts (checked: states no direct-charges-only restriction)
