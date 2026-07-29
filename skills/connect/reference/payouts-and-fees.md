# Connect — Application Fees & Payouts (reference)

Pinned API version: **`2026-06-24.dahlia`**. Companion to `../SKILL.md`. SDK-neutral (raw REST +
one-line cross-SDK note). Amounts are integer **minor units** (see stripe-suite:integration shared foundations
§3); zero-decimal-currency rules apply to fee and payout amounts identically. **Note:** HUF and TWD are
treated as zero-decimal specifically for **payouts** (multiples of 100) even though they are 2-decimal for
charges — do not assume charge/payout symmetry.

---

## 1. Application fees (the platform's take rate)

Set via `application_fee_amount` on a PaymentIntent/Charge — works with **Direct** or **Destination**
charge patterns. (In the **Separate** pattern the "fee" is instead just the amount you don't transfer;
no ApplicationFee object is involved in the basic case — see `charge-types.md`.)

**Constraints:**
- Positive integer, **strictly less than** the charge amount, capped at the captured amount.
- Stripe does **not** charge additional fees on top of the application fee itself.
- **Default settlement mode = net settlement:** Stripe deducts the application fee from the transaction
  **before** it settles into the connected account's balance (rather than settling gross then debiting).

**Alternative — Platform Pricing Tool** (no-code Dashboard rule engine): define fee-% rules without
hardcoding `application_fee_amount` per request. Available when `controller.fees.payer` is set to
`application` (Accounts v2 equivalent: `defaults.responsibilities.fees_collector` = `application`) — i.e.
only to platforms that are themselves responsible for paying Stripe's fees
(https://docs.stripe.com/connect/platform-pricing-tools: "you can use the platform pricing tools ... as
long as the account's `controller.fees.payer` is the Connect platform (`application`)"). **Correction:**
the `stripe` value does **not** also qualify as the original phrasing implied — it denotes the opposite
party. Per https://docs.stripe.com/connect/direct-charges-fee-payer-behavior, `stripe` (Accounts v2) /
`account` (Accounts v1) means the **connected account** pays and Stripe collects its fees directly from
it; only `application` means the **platform** pays. **UNVERIFIED** — the exact taxonomy of transaction
properties usable to build a pricing rule (amount tiers, payment method, product line, etc.) was not
enumerated on the fetched page; cross-check the Dashboard UI before assuming full coverage.

**ApplicationFee object** (`/v1/application_fees/{id}`):
- Reports its own `amount` field.
- The full breakdown (Stripe's own cut vs the platform's commission) requires expanding/retrieving the
  associated **BalanceTransaction** (`/v1/balance_transactions/{id}`).
- List: `GET /v1/application_fees`. Dashboard: `dashboard.stripe.com/connect/application_fees`.
- **Full field list** (confirmed via https://docs.stripe.com/api/application_fees/object): `id`,
  `object`, `account` (expandable), `amount`, `amount_refunded`, `application` (expandable),
  `balance_transaction` (expandable, nullable), `charge` (expandable), `created`, `currency`,
  `fee_source` (nullable object — polymorphic source of the fee), `livemode`, `originating_transaction`
  (expandable, nullable — the platform-account charge ID, present only when the fee came from a
  `destination`-parameter charge), `refunded` (boolean — stays `false` even on a *partial* refund),
  `refunds` (list).

**Refund an application fee:**
```
curl https://api.stripe.com/v1/application_fees/{{FEE_ID}}/refunds -u sk_test_...:
```
Cross-SDK: stripe-node `stripe.applicationFees.createRefund(feeId)`;
stripe-php `$stripe->applicationFees->createRefund($feeId)`;
stripe-python `stripe.ApplicationFee.create_refund(fee_id)`.
(For a **direct-charge** refund, you instead pass `refund_application_fee=true` on the refund itself —
see `charge-types.md`.)

**Event — `application_fee.created`:** for **direct charges** this object is created **asynchronously by
default**. If you need it synchronously (e.g. immediate UI feedback), pass `expand[]=application_fee` on
the charge/PI create call, at the cost of added latency. See stripe-suite:webhooks for handling.

**Regional restriction — Brazil:** platforms domiciled outside Brazil **cannot** collect application fees
on Brazilian connected accounts (regulatory).

**Fee payer determination (direct charges), confirmed via
https://docs.stripe.com/connect/direct-charges-fee-payer-behavior:** set once, at connected-account
creation, via `controller.fees.payer` (Accounts v1) or `defaults.responsibilities.fees_collector`
(Accounts v2) — it cannot be changed afterwards. Values: `application` — the **platform** pays all
direct-charge fees, Stripe product fees (Radar, Card Account Updater, Instant Payouts), and Connect fees;
`stripe` (v2) / `account` (v1) — the **connected account** pays and Stripe collects its fees directly
from it, with no Connect fee charged to either party; `application_custom` / `application_express` —
legacy behavior for `type=custom` / `type=express` accounts, varies by product. Any activity billed at
the platform-account level (e.g. indirect charges, card updates on the platform account) is always billed
to the platform regardless of this setting.

---

## 2. Payouts to connected accounts

**Default behavior:** any charge attributed to a connected account (destination/separate flows, or direct
charges) accumulates in that account's Stripe balance and pays out automatically on a **daily rolling
basis** (schedule configurable).

### Payout schedule

Set via `POST /v1/accounts/{{ACCOUNT_ID}}` with a `settings[payouts][schedule]` hash (Accounts v1).
Confirmed parameters (https://docs.stripe.com/api/accounts/update): `interval` — one of `daily`,
`weekly`, `monthly`, `manual` (default `daily`); `delay_days` — integer, or the string `minimum`
(the lowest value available for the account's country; default `minimum`; stays frozen at its last
configured value while `interval=manual`); `monthly_anchor` — integer 1–31, required only when
`interval=monthly` (a payout nominally due the 29th–31st instead lands on the last day of a shorter
month); `weekly_anchor` — a weekday name (e.g. `monday`), required only when `interval=weekly`.

**Correction — a newer, separate Accounts v2 shape also exists:** for v2 accounts the equivalent lives
under `POST /v1/accounts/{{ACCOUNT_ID}}/balance_settings` as `payments.payouts.schedule` (`interval`,
`weekly_payout_days` array, `monthly_payout_days` array) plus a distinct
`settlement_timing.delay_days_override` (https://docs.stripe.com/connect/manage-payout-schedule). Do not
mix the two shapes — pick the one matching the connected account's model (v1 vs v2).

### Manual payouts

`POST /v1/payouts` with header `Stripe-Account: {{ACCT_ID}}`. Confirmed full parameter list
(https://docs.stripe.com/api/payouts/create): required `amount` (positive integer, minor units) and
`currency`; optional `description`, `destination` (a bank account or card ID — defaults to the account's
default external account for that currency if omitted), `metadata`, `method` (`standard` or `instant` —
`instant` supported only for debit cards/bank accounts in certain countries), `payout_method` (a v2
FinancialAccount ID), `source_type` (`bank_account`, `card`, or `fpx`), `statement_descriptor` (≤22
chars; US ACH payouts truncate to 10 per the NACHA standard).
```
curl https://api.stripe.com/v1/payouts -u sk_test_...: \
  -H "Stripe-Account: {{ACCT_ID}}" \
  -d amount=... -d currency=...
```
Cross-SDK: stripe-node `stripe.payouts.create({...}, { stripeAccount: acct })`;
stripe-php `$stripe->payouts->create([...], ['stripe_account' => $acct])`.

### Instant Payouts

Connected accounts can cash out their balance instead of waiting for the schedule. Confirmed via
https://docs.stripe.com/connect/instant-payouts: "Instant Payouts are available anytime, including
weekends and holidays, and funds are typically sent to the associated bank account within 30 minutes"
(delays possible depending on the receiving institution). **Fee: Stripe charges 1% per instant payout**,
regardless of the platform's monetization strategy. **Eligibility:** both platform and connected account
must be in a supported country (AE, AU, CA, DK, EU, GB, HK, MY, NO, NZ, SE, SG, US); the payout must be in
local currency; the external account must be an eligible type for that country (e.g. debit cards or
select bank accounts in US/GB/EU/SE/DK/SG/AU; debit cards only in CA/CZ/HU/NO/PL/RO/NZ/MY/AE; select bank
accounts only in HK). Verify per-account eligibility via
`GET /v1/accounts/{{ACCT_ID}}/external_accounts` with `Stripe-Account` — an `"instant"` entry in
`available_payout_methods` confirms it.

### Payout object & status

- `status`: `pending` until submitted to the bank, then `in_transit`, then `paid` on success, or
  `failed`/`canceled` (within 5 business days) — Stripe notes some payouts that fail can initially show as
  `paid` before flipping to `failed` (confirmed via https://docs.stripe.com/api/payouts/object).
- `failure_code` present on failed payouts (enum, e.g. `insufficient_funds`, `account_closed`,
  `invalid_account_number`, `debit_not_authorized`, `bank_account_restricted`, `could_not_process`, and others).
- **Full field list** (confirmed via https://docs.stripe.com/api/payouts/object): `id`, `object`,
  `amount`, `application_fee` (expandable), `application_fee_amount`, `arrival_date`, `automatic`,
  `balance_transaction` (expandable), `created`, `currency`, `description`, `destination` (expandable),
  `failure_balance_transaction` (expandable), `failure_code`, `failure_message`, `livemode`, `metadata`,
  `method` (`standard`/`instant`), `original_payout` (expandable), `payout_method`,
  `reconciliation_status` (`completed`/`in_progress`/`not_applicable`), `reversed_by` (expandable),
  `source_type` (`card`/`fpx`/`bank_account`), `statement_descriptor`, `status`, `trace_id` (object with
  `status` + `value`), `type` (`bank_account`/`card`).

### Webhooks (see stripe-suite:webhooks)

`payout.created`, `payout.updated`, `payout.paid`, `payout.failed`, plus
`account.external_account.updated` (fired when a payout failure disables/flags the external account).

### External payout accounts (bank / debit card)

- For accounts **without Dashboard access** (e.g. Custom / `stripe_dashboard.type=none`), external payout
  accounts are managed by the **platform**, not the connected-account holder.
- Stripe recommends **Financial Connections** (US) to let connected accounts link bank accounts directly,
  reducing first-payout failures from manual-entry errors.
- **Bank account ownership verification** is required for **US and India** connected accounts specifically
  — satisfy via Dashboard document upload or the API `documents[bank_account_ownership_verification]` hash.
  (Test values: routing `110000000` + account `000999999991` finalizes fast; `…992` requires a document
  upload — see `accounts-and-onboarding.md` §4.)

---

## Sources

- https://docs.stripe.com/connect/saas/tasks/app-fees
- https://docs.stripe.com/api/application_fees
- https://docs.stripe.com/connect/direct-charges-fee-payer-behavior
- https://docs.stripe.com/connect/platform-pricing-tools
- https://docs.stripe.com/connect/payouts-connected-accounts
- https://docs.stripe.com/connect/payouts-bank-accounts
- https://docs.stripe.com/connect/instant-payouts
- https://docs.stripe.com/connect/manage-payout-schedule
- https://docs.stripe.com/api/accounts/update
- https://docs.stripe.com/api/payouts/create
- https://docs.stripe.com/api/payouts/object
- https://docs.stripe.com/api/application_fees/object
- https://docs.stripe.com/currencies
