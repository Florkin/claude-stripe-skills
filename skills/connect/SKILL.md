---
name: connect
description: >
  Use for Stripe Connect — platforms and marketplaces that onboard third-party sellers/providers,
  route money to them, and take a cut. Covers connected-account creation (controller properties vs
  legacy standard/express/custom types vs Accounts v2), the three charge topologies (direct /
  destination / separate charges and transfers), application fees, onboarding (Stripe-hosted account
  links vs embedded Connect components), KYC/verification requirements, and payouts to connected
  accounts. Triggers — "Connect", "platform", "marketplace", "connected account", "split funds",
  "split a payment", "pay out sellers/drivers/hosts/providers", "application fee", "platform fee",
  "take rate/commission", "Stripe-Account header", "acct_", "on_behalf_of", "transfer_data",
  "destination charge", "direct charge", "separate charges and transfers", "transfer", "account link",
  "account onboarding", "embedded onboarding", "account session", "payout to seller", "KYC",
  "requirements/currently_due", "account.updated". API version pinned 2026-06-24.dahlia.
model: sonnet
---

# Stripe Connect

Building payments for a **platform / marketplace**: you (the platform) onboard third-party sellers,
service providers, or creators (**connected accounts**), move money to them, and typically keep a
commission. Connect is orthogonal to *how* the payment is accepted — you still use PaymentIntents +
a payment surface (see **stripe-suite:payments**). Connect adds three things on top: **who the account is**,
**how funds are routed and split**, and **who is liable**.

**API version pinned: `2026-06-24.dahlia`.** New here? Route through **stripe-suite:integration** first.

## When to use / decision tree

### 1. Which account model?

**Stripe's current guidance (verified 2026-07, primary sources below):** the legacy `type` param
(Standard / Express / Custom) is **obsolete** — don't start new integrations on it. Stripe's stated
direction for new work is **Accounts v2** (role-based), *but* v2 is currently surfaced under
`2026-06-24.preview`, **not** the stable pinned `2026-06-24.dahlia` — still preview-gated. The three
models at a glance (field-level detail in `reference/accounts-and-onboarding.md`):

```
Legacy `type` param (standard | express | custom)  ── OBSOLETE — existing integrations only, don't start here
        │  migration to controller props is optional & backward compatible
        ▼
Controller properties (v1, POST /v1/accounts, no `type`)  ◄── DEFAULT for new work (GA on the pinned version)
        │  set fees.payer / losses.payments / requirement_collection / stripe_dashboard.type explicitly
        ▼
Accounts v2 (POST /v2/core/accounts)  ── Stripe's recommended direction; role-based
        │  configuration.{merchant,customer,recipient}; for multi-role / Customer-replacement accounts
        ⚠  preview-gated: Stripe-Version 2026-06-24.preview, not the pinned .dahlia — verify GA before shipping
```

Pick behavior first, then map it:

| You want… | ≈ legacy type (obsolete — reference only) | Controller properties — set these explicitly (verified mapping) |
|---|---|---|
| Seller owns liability + full Stripe Dashboard, least platform effort | **Standard** | `fees.payer=account`, `losses.payments=stripe`, `requirement_collection=stripe`, `stripe_dashboard.type=full` |
| Platform owns liability, seller gets a lightweight Express Dashboard | **Express** | `fees.payer=application`, `losses.payments=application`, `requirement_collection=stripe`, `stripe_dashboard.type=express` |
| Platform owns everything incl. KYC, seller has no Stripe Dashboard | **Custom** | `fees.payer=application`, `losses.payments=application`, `requirement_collection=application`, `stripe_dashboard.type=none` |

`type` and `country` are **immutable** after creation. Express/Custom cost more in Stripe fees than
Standard. Full field-by-field detail: `reference/accounts-and-onboarding.md`.

### 2. Which charge topology?

The pivotal question: **does the end customer transact with the connected account, or with you?**

```
Customer's relationship is with the SELLER (seller is merchant of record)
   └─► DIRECT charge   (create on connected account via Stripe-Account header)
       liability: connected account · take a cut with application_fee_amount

Customer's relationship is with the PLATFORM, ONE known recipient at charge time
   └─► DESTINATION charge   (create on platform, transfer_data[destination]=acct_…)
       liability: platform (can reverse transfer) · take a cut with application_fee_amount

Customer pays PLATFORM, split across N recipients OR recipient unknown at charge time
   └─► SEPARATE charges and transfers   (charge on platform, then POST /v1/transfers, N times)
       liability: platform · "fee" = the delta you don't transfer · bucket with transfer_group
```

| Topology | Use when | Disputes/refunds liable | Fee mechanism |
|---|---|---|---|
| Direct | Seller is the merchant customers recognize (often Standard) | Connected account | `application_fee_amount` |
| Destination | Platform mediates, single recipient known at charge time | Platform (reverse transfer to claw back) | `application_fee_amount` or `transfer_data[amount]` |
| Separate | Multi-party split, or recipient not yet known | Platform | Transfer less than the charge |

Full examples + fee math + dashboard-visibility nuances: `reference/charge-types.md`.

### 3. Which onboarding surface?

```
Fastest, lowest maintenance, Stripe-branded page          ─► Stripe-HOSTED (Account Links)
Keep users inside your app, themeable, richer control     ─► EMBEDDED (Connect components / ConnectJS)
Fully custom API-driven form                              ─► possible but Stripe steers you away
                                                             (migrate-from-api-onboarding exists to
                                                              move people OFF it) — avoid for new work
```

Both hosted and embedded read the same `requirements` and auto-render the correct localized KYC form —
strongly preferred over hand-building forms against the raw Accounts/Persons API, because KYC rules vary
heavily by country and change over time. Details: `reference/accounts-and-onboarding.md`.

## Canonical flow (hosted onboarding + destination charge, the common marketplace path)

SDK-neutral; raw REST shown, cross-SDK note after each. All amounts are integer **minor units**
(see stripe-suite:integration shared foundations §3); zero-decimal-currency rules apply to
`amount` / `application_fee_amount` / `transfer_data[amount]` identically.

1. **Create the connected account** (once per seller). Idempotency-Key recommended on this write.
   ```
   curl https://api.stripe.com/v1/accounts -u sk_test_...: \
     -d "controller[fees][payer]=application" \
     -d "controller[losses][payments]=application" \
     -d "controller[stripe_dashboard][type]=express"
   ```
   Cross-SDK: stripe-php `$stripe->accounts->create([...])`; stripe-node `stripe.accounts.create({...})`;
   stripe-python `stripe.Account.create(...)`. Returns `acct_…`.

2. **Create an Account Link** and redirect the seller to its short-lived URL (expires in minutes).
   ```
   curl https://api.stripe.com/v1/account_links -u sk_test_...: \
     -d "account={{ACCT_ID}}" \
     --data-urlencode "refresh_url=https://example.com/refresh" \
     --data-urlencode "return_url=https://example.com/return" \
     -d type=account_onboarding \
     -d "collection_options[fields]=eventually_due"
   ```
   `refresh_url` is hit if the link expired / was reused / opened out of context → mint a fresh link.
   `return_url` is hit on completion or "save for later". `fields`: `eventually_due` (collect all upfront)
   or `currently_due` (minimal friction, incremental).

3. **On `return_url`, re-retrieve the account** and inspect `requirements` — the redirect carries **no**
   status param, so you cannot infer completion from the URL.
   ```
   curl https://api.stripe.com/v1/accounts/{{ACCT_ID}} -u sk_test_...:
   ```

4. **Wait for capabilities to go active.** Before charging, the account needs the relevant capability
   (`card_payments` for direct charges; `transfers` for destination/separate). Check
   `capabilities.<name>.status == "active"`.

5. **Accept the payment + take your cut** (destination charge on the platform):
   ```
   curl https://api.stripe.com/v1/payment_intents -u sk_test_...: \
     -d amount=1000 -d currency=usd \
     -d "automatic_payment_methods[enabled]=true" \
     -d application_fee_amount=123 \
     -d "transfer_data[destination]={{ACCT_ID}}"
   ```
   (Direct-charge variant instead adds header `-H "Stripe-Account: {{ACCT_ID}}"` and drops
   `transfer_data`.) Confirm the PaymentIntent client-side exactly as in **stripe-suite:payments**.

6. **Payouts happen automatically.** Funds accrue in the connected account's Stripe balance and pay out
   on a daily rolling schedule by default (configurable; manual and Instant Payouts also exist).

7. **Track everything asynchronously via webhooks** (see **stripe-suite:webhooks**): `account.updated`
   (requirements/capabilities change over the account's whole life, not just at onboarding),
   `payout.paid` / `payout.failed`, `application_fee.created`.

## Key objects & fields

- **Account** (`acct_…`): `controller.{fees.payer, losses.payments, requirement_collection, stripe_dashboard.type}`,
  `type` (`standard|express|custom`, or `none` when controller props set directly), `country` (immutable),
  `capabilities.<name>.{status, requested}` (`status` = `active|pending|inactive`), `requirements`,
  `company.*`, and nested **Person** objects.
- **`requirements`**: `currently_due[]`, `eventually_due[]`, `past_due[]`, `pending_verification[]`,
  `disabled_reason` (e.g. `requirements.past_due`), and `entries[]` of
  `{requirement, description, status, errors:[{code, description}]}` for human-readable per-field detail.
- **AccountLink**: `account`, `url` (short-lived), `type=account_onboarding`, `refresh_url`, `return_url`,
  `collection_options[fields]`.
- **AccountSession** (embedded): `account`, `components[<name>][enabled]`, returns `client_secret`.
- **Transfer** (`tr_…`, separate flow): `destination`, `amount`, `currency`, `source_transaction`
  (ties to the originating charge/PI for reconciliation + fund availability), `transfer_group`.
- **ApplicationFee** (`/v1/application_fees/{id}`): `amount`; full breakdown (Stripe's cut vs your
  commission) requires the associated **BalanceTransaction**.
- **Payout** (`po_…`): `status` = `pending → in_transit → paid`, or `failed`/`canceled`; `failure_code`.

## Gotchas

- **Direct-charge refunds do not auto-refund your application fee.** Pass `refund_application_fee=true`
  explicitly on the refund (with the `Stripe-Account` header).
- **Direct-charge objects live on the connected account**, not the platform — you must query with the
  `Stripe-Account` header to see them (limits third-party analytics visibility).
- **`Stripe-Account` header ≠ a second API key.** You always use the *platform's* own secret/restricted
  key; the header scopes the call to act "as" the connected account. Don't confuse it with a connected
  account's own Dashboard-issued key.
- **`application_fee_amount` must be a positive integer strictly less than the charge amount** and is
  capped at the captured amount. Stripe adds no extra fee on top of the application fee itself.
- **Destination charges: the platform pays Stripe's processing fee on the full amount** and is liable
  for refunds/disputes by default — you recover funds by reversing the transfer.
- **`transfer_data[amount]` hides the total from the seller**; `application_fee_amount` lets the seller
  see both the total and your commission. Choose per how much transparency you want.
- **`application_fee.created` is asynchronous by default for direct charges.** For synchronous UI
  feedback, `expand[]=application_fee` on the charge/PI create call (adds latency).
- **Regional: Brazil** — platforms domiciled outside Brazil cannot collect application fees on Brazilian
  connected accounts.
- **Cross-border destination/separate charges** have region-specific support that may require
  `on_behalf_of` — check `docs.stripe.com/connect/charges` regional tables before assuming worldwide
  support (**UNVERIFIED**: exact region list not confirmed in research).
- **Onboarding completion is not signalled by the return redirect** — always re-retrieve the account
  and read `requirements`.
- **Accounts v2 — auth differs from v1 (partially re-verified 2026-07):** v2 endpoints use
  `Authorization: Bearer sk_…`, **not** v1's HTTP Basic (`-u sk_…:`). **Confirmed** on
  `docs.stripe.com/api/v2/core/event_destinations/create`, whose v2 example uses Bearer auth *and*
  `Stripe-Version: 2026-06-24.dahlia` — so the pinned dahlia version **does** apply to v2 core endpoints.
  **Resolved (verified 2026-07, `connect/accounts-v2`):** the *Accounts* v2 creation resource itself
  requires `Stripe-Version: 2026-06-24.preview` — i.e. still **preview-gated**, even though other v2 core
  endpoints (e.g. event_destinations) are GA under dahlia. Pin `.preview` for Accounts-v2 calls; the v1
  controller-properties path above remains the safe GA default for new integrations.

## Testing

Connect test-mode helpers (test keys only; never real PII/documents). Full tables:
`reference/accounts-and-onboarding.md`.

- **Personal ID number** (`individual.id_number`): `000000000` → success; `111111111` → match failure
  (adds to `currently_due`); `222222222` → immediate synchronous match.
- **DOB** (`individual.dob`): `1901-01-01` match; `1902-01-01` instant match; `1900-01-01` triggers OFAC alert.
- **Business tax ID**: `000000000` match; `000000001` nonprofit; `111111111` no match;
  `111111112` not issued; `222222222` instant match.
- **Document tokens**: `file_identity_document_success` / `file_identity_document_failure` instead of real
  uploads (hosted test images take priority if both present).
- **Instant-verification trigger cards** (with `on_behalf_of`/direct charges): `4000000000004202`
  (`tok_visa_triggerNextRequirements`), `4000000000004210` (`tok_visa_triggerChargeBlock`),
  `4000000000004236` (`tok_visa_triggerPayoutBlock`) — only bite when `eventually_due` items are pending.
- **Bank ownership** (US/India): routing `110000000` + account `000999999991` finalizes fast;
  `…992` requires a document upload.
- **Phone**: `0000000000` succeeds. **High-risk**: append `_high_risk` to `company.name`.
  **SMS code** during test onboarding: `000-000`.
- Standard payment test cards, 3DS cards, and the **Stripe CLI** (`stripe listen` / `stripe trigger`)
  are in stripe-suite:integration shared foundations §5–6.

## Security checklist

- Platform secret/**restricted** key stays server-side only; never ship it or a connected account's key
  to the client. Prefer a restricted key scoped to the Connect resources you use.
- **Idempotency-Key** on every write: account creation, account links/sessions, PaymentIntents,
  transfers, payouts, refunds (shared foundations §2).
- **Verify webhook signatures** on `account.updated`, `payout.*`, `application_fee.created`, etc. — see
  **stripe-suite:webhooks**. A Connect webhook endpoint's own pinned API version is independent of your SDK pin.
- Test mode first (`acct_` created with `sk_test_`) before live; never mix test/live keys in one request.
- Don't trust the onboarding return redirect for state — re-retrieve the account server-side.
- Embedded onboarding: Stripe user authentication is **on by default**; only `disable_stripe_user_authentication`
  when the platform genuinely owns identity assurance itself.

## Reference

- `reference/accounts-and-onboarding.md` — account models (types / controller properties / Accounts v2),
  hosted vs embedded onboarding, KYC/verification fields, Connect test-mode values.
- `reference/charge-types.md` — direct / destination / separate charges: full examples, fee math,
  liability, dashboard visibility, decision matrix.
- `reference/payouts-and-fees.md` — application fees (object, refund, settlement, regional) and payouts
  to connected accounts (schedule, manual, Instant, external accounts, bank verification, webhooks).

Sibling skills: **stripe-suite:integration** (router — start here), **stripe-suite:payments** (PaymentIntents +
payment surfaces you build charges on), **stripe-suite:webhooks** (verifying and handling `account.*`,
`payout.*`, `application_fee.*` events).
