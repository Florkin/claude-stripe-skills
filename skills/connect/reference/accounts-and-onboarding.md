# Connect — Accounts & Onboarding (reference)

Pinned API version: **`2026-06-24.dahlia`**. Companion to `../SKILL.md`. SDK-neutral (raw REST +
one-line cross-SDK note). Amounts are integer minor units (see stripe-suite:integration shared foundations §3).

---

## 1. Account model — three coexisting approaches

**Legacy `type` (Standard/Express/Custom) is now obsolete** — don't start new integrations on it
(`integration-recommendations`). Stripe's stated direction for new work is **Accounts v2** (role-based),
*but* v2 is currently surfaced under `2026-06-24.preview`, not the stable pinned `2026-06-24.dahlia` (still
preview-gated). So the shippable-on-GA default for new integrations is **controller properties** (v1, no
`type`) — the same liability/fees/dashboard choices, set explicitly; move to v2 for multi-role accounts or
once it is GA on your pinned version. Legacy `type` stays documented below for reading/maintaining existing accounts.

### 1a. Legacy account types (v1, `type` param) — OBSOLETE (existing integrations only)

| Aspect | Standard | Express | Custom |
|---|---|---|---|
| Integration effort | Very low | Low | High |
| Fraud/dispute liability | Connected account (direct charges) | Platform | Platform |
| Identity verification | Stripe | Stripe | Platform or Stripe |
| Dashboard access | Full | Express Dashboard | None |
| Charge types allowed | Direct only | Destination, Separate, Direct | Destination, Separate, Direct |
| Auto compliance/country updates | Yes | Yes | No |

Constraints: `type` and `country` are **immutable** after creation. Express/Custom incur additional
Stripe fees vs Standard.

Recommended charge-type per account type (from `integration-recommendations`; **UNVERIFIED** — search
snippet, not a direct fetch, treat as directional): Standard → direct only; Express → destination or
separate; Custom → any of the three.

Raw create:
```
curl https://api.stripe.com/v1/accounts -u sk_test_...: -d type=standard
curl https://api.stripe.com/v1/accounts -u sk_test_...: -d type=express
curl https://api.stripe.com/v1/accounts -u sk_test_...: \
  -d type=custom -d "capabilities[transfers][requested]=true" -d country=US
```
Cross-SDK: stripe-php `$stripe->accounts->create(['type'=>'express'])`;
stripe-node `stripe.accounts.create({ type: 'express' })`;
stripe-python `stripe.Account.create(type='express')`.

### 1b. Controller properties (v1, no `type`) — RECOMMENDED for new v1

The `controller` object makes liability/fees/KYC/dashboard explicit instead of implied by a `type` label:

```
controller[fees][payer]              # "stripe" | "account" | "application"
                                     #   (legacy "application_express"/"application_custom" appear on
                                     #    type-created accounts; set directly it is "application")
controller[losses][payments]         # "stripe" | "application"   (negative-balance/dispute liability)
controller[requirement_collection]   # "stripe" | "application"   (who collects KYC requirements)
controller[stripe_dashboard][type]   # "full" | "express" | "none"
```

**Verified mapping** (via the migrate-to-controller-properties page):

| Legacy | `fees.payer` | `losses.payments` | `requirement_collection` | `stripe_dashboard.type` |
|---|---|---|---|---|
| Standard | `account` | `stripe` | `stripe` | `full` |
| Express | `application_express` (or `application` set directly) | `application` | `stripe` | `express` |
| Custom | `application_custom` (or `application` set directly) | `application` | `application` | `none` |

Controller-native examples (no `type`; the account's `type` field then returns `none`):
```
# Express-equivalent
curl https://api.stripe.com/v1/accounts -u sk_test_...: \
  -d "controller[stripe_dashboard][type]=express" \
  -d "controller[fees][payer]=application" \
  -d "controller[losses][payments]=application"

# Custom-equivalent
curl https://api.stripe.com/v1/accounts -u sk_test_...: \
  -d "controller[stripe_dashboard][type]=none" \
  -d "controller[fees][payer]=application" \
  -d "controller[losses][payments]=application" \
  -d "controller[requirement_collection]=application" \
  -d "capabilities[transfers][requested]=true" -d country=US
```
Migration from `type` to controller props is **optional and backward compatible**.

### 1c. Accounts v2 (`/v2/core/accounts`) — role-based; Stripe's recommended direction, still preview-gated

- Endpoint: `POST https://api.stripe.com/v2/core/accounts`.
- Auth: `Authorization: Bearer sk_...` (Bearer, **not** v1 Basic auth) + header `Stripe-Version: <version>`.
  **Version status (verified 2026-07, primary source `connect/accounts-v2`):** v2 is surfaced under
  `2026-06-24.preview`, **not** the stable pinned `2026-06-24.dahlia` — still preview-gated. Recommended
  for new integrations as the forward path (`integration-recommendations`), but pin `2026-06-24.preview`
  for v2 calls and confirm GA before making v2 the default on a stable-pinned integration.
- **Configurations** replace a single `type`/`controller`; an account can hold several at once:
  - `configuration.merchant` — accept payments (capabilities like `card_payments`, `stripe_balance.payouts`)
  - `configuration.customer` — the account acts as a Customer replacement
  - `configuration.recipient` — receive transfers (`stripe_balance.stripe_transfers`)
- `identity` centralizes KYC-ish fields: `identity.country`, `identity.entity_type`,
  `identity.business_details.registered_name` (vs v1's flatter/distributed fields).
- Top-level `dashboard` (e.g. `"full"`) and `defaults.responsibilities.fees_collector` / `.losses_collector`
  = `"stripe"` | `"application"` — v2's analogues of v1's `controller[stripe_dashboard]` / fees / losses fields.
- Sparse responses via `?include[]=configuration.merchant&include[]=identity&include[]=requirements`.
- To use an Account **as a Customer**: pass `customer_account=acct_...` (not `customer=cus_...`) on
  endpoints like `/v1/setup_intents`. v1 accounts cannot be passed as `customer`; v2 accounts with the
  `customer` role can.

---

## 2. Onboarding

Both surfaces read the **same** underlying `requirements` via the Accounts API and auto-render the correct
localized KYC form. Strongly prefer hosted or embedded over hand-building forms against the raw API
(`migrate-from-api-onboarding` exists specifically to move platforms off pure-API onboarding;
**UNVERIFIED** granular reasons).

### 2a. Stripe-hosted (Account Links)

1. Create the connected account (see §1).
2. Create an Account Link:
   ```
   curl https://api.stripe.com/v1/account_links -u sk_test_...: \
     -d "account={{ACCT_ID}}" \
     --data-urlencode "refresh_url=https://example.com/refresh" \
     --data-urlencode "return_url=https://example.com/return" \
     -d type=account_onboarding \
     -d "collection_options[fields]=eventually_due"
   ```
   Cross-SDK: stripe-php `$stripe->accountLinks->create([...])`;
   stripe-node `stripe.accountLinks.create({...})`; stripe-python `stripe.AccountLink.create(...)`.
   - `refresh_url` — hit if the link expired, was already visited, or opened out of context → mint a
     fresh link and redirect again.
   - `return_url` — hit after completion or "save for later".
   - `collection_options[fields]` — `eventually_due` (collect everything upfront) or `currently_due`
     (incremental, minimal friction).
3. Redirect the seller to the returned `url` (short-lived, minutes).
4. On `return_url`, **re-retrieve the account** (`GET /v1/accounts/{id}`) and inspect `requirements` —
   the redirect carries no status param.
5. Subscribe to webhook `account.updated` to track requirement/capability changes over the account's whole
   lifetime (see stripe-suite:webhooks).

### 2b. Embedded (Connect embedded components / ConnectJS)

1. Server — create an Account Session:
   ```
   curl https://api.stripe.com/v1/account_sessions -u sk_test_...: \
     -d "account={{ACCT_ID}}" \
     -d "components[account_onboarding][enabled]=true"
   ```
   Response contains `client_secret`. Cross-SDK: stripe-node `stripe.accountSessions.create({...})`;
   stripe-php `$stripe->accountSessions->create([...])`.
2. Client — initialize **once per session**, then reuse the instance for all components:
   ```js
   const stripeConnectInstance = stripeConnect.loadConnectAndInitialize({ clientSecret });
   const accountOnboarding = stripeConnectInstance.create('account-onboarding');
   accountOnboarding.setOnExit(() => {/* user left flow */});
   accountOnboarding.setOnStepChange((stepChange) => {/* stepChange.step */});
   container.appendChild(accountOnboarding);
   ```
3. Optional customization: `setFullTermsOfServiceUrl`, `setRecipientTermsOfServiceUrl`,
   `setPrivacyPolicyUrl`, and `setCollectionOptions({ fields: 'eventually_due'|'currently_due',
   futureRequirements: 'include', requirements: { exclude: [...], only: [...] } })` — `exclude` to
   hand-roll a custom form for specific fields while the component handles the rest; `only` to restrict
   the component to specific fields.
4. Auth: Stripe user authentication is **on by default**; opt out with
   `disable_stripe_user_authentication` only if the platform handles auth itself.
5. Supports **networked onboarding**: an owner of multiple Stripe accounts can reuse previously-submitted
   business info across accounts.

Hosted = Stripe's own branded page; embedded = themeable component inside your app. A fully custom
API-driven UI is possible but discouraged for new work.

---

## 3. KYC / verification data model

Collected on the **Account** (business-level, `company.*`) and nested **Person** objects (individual
humans: owners/directors/executives/representatives), via the Accounts and Persons APIs during
custom/API-driven onboarding. Hosted/embedded surfaces populate these for you.

**Individual / sole-prop fields:** `first_name`, `last_name`, `dob` (YYYY-MM-DD),
`address.{line1,city,state,postal_code,country}`, `nationality`, `id_number` (country-specific, e.g. SSN
in US), `email`.

**Company fields:** `company.name`, `company.tax_id`, `company.address.*`,
`company.verification.document.{front,back}` (file ids), and the booleans `company.owners_provided`,
`company.executives_provided`, `company.directors_provided` (confirm all required Person records submitted).

**Person object (each owner/director/executive/rep):** the personal fields above, plus
`relationship.{owner,executive,director,representative}` (booleans), `relationship.percent_ownership`,
`verification.document.{front,back}`, and a
`documents.{primary_verification,secondary_verification}.front_back.{front,back}` structure for
enhanced-verification countries.

**`requirements` object (on Account):** `currently_due[]`, `eventually_due[]`, `past_due[]`,
`pending_verification[]`, `disabled_reason`, and `entries[]` of
`{requirement, description, status, errors:[{code, description}]}` for human-readable per-field detail
(e.g. `verification_missing_document`).

**`capabilities.{card_payments,transfers,...}`:** `.status` = `active | pending | inactive`,
plus `.requested` (boolean).

**Regional variations (existence confirmed; full per-country tables at
`docs.stripe.com/acceptable-verification-documents` are UNVERIFIED — not fetched in full):** Japan needs
`*_kana`/`*_kanji` name/address variants; UAE needs commercial license + bank ownership verification; EU
needs UBO/director relationship + possible digital attestations; Singapore needs UEN + ultimate-beneficial-
owner proof; Thailand needs enhanced identity verification via Stripe Identity.

**Recommendation:** because KYC rules vary heavily by country and change over time, prefer hosted/embedded
onboarding (which auto-render the correct localized form); the `disabled_reason`/`entries` mechanism exists
to keep custom UIs in sync when you do build your own.

---

## 4. Connect test-mode values (test keys only — never real PII/documents)

**Personal ID number** (`individual.id_number`):

| Value | Result |
|---|---|
| `000000000` (or `0000` last-4 SSN) | Success match |
| `111111111` | Match failure → adds to `currently_due` |
| `222222222` | Immediate match, returned synchronously in the response (not via webhook) |

**DOB** (`individual.dob`):

| Value | Result |
|---|---|
| `1901-01-01` | Match |
| `1902-01-01` | Immediate/instant match in response |
| `1900-01-01` | Triggers OFAC alert |

**Personal address** (`individual.address.line1`, with realistic city/state/postal_code):
`address_full_match` (success) · `address_no_match` (adds to `currently_due`) · `address_line1_no_match`
(fails validation).

**Business tax ID** (`company.tax_id` / `identity.business_details.id_numbers`):

| Value | Result |
|---|---|
| `000000000` | Match |
| `000000001` | Nonprofit match |
| `111111111` | No match |
| `111111112` | Tax ID not issued |
| `222222222` | Immediate/instant match |

**Business address** (`company.address.line1`): `address_full_match` (payments+payouts enabled) ·
`address_no_match` (payments only) · `address_line1_no_match` (neither enabled).

**Document upload tokens:** `file_identity_document_success` / `file_identity_document_failure` instead of
real uploads; literal test images at `https://d37ugbyn3rpeym.cloudfront.net/docs/identity/success.png`
and `.../failed.png` (test images take priority over ID-number-triggered tokens if both present).

**Instant-verification trigger cards** (with `on_behalf_of` / direct connected-account charges):
`4000000000004202` → `tok_visa_triggerNextRequirements` (moves next requirements into `currently_due`);
`4000000000004210` → `tok_visa_triggerChargeBlock`; `4000000000004236` → `tok_visa_triggerPayoutBlock`.
Requires the connected account to actually have `eventually_due` items pending.

**Bank account ownership verification** (US/India): routing `110000000` + account `000999999991` →
finalizes quickly; same routing + `000999999992` → requires a document upload (the "needs supporting doc"
branch).

**Phone validation** (`business_profile.support_phone`, `company.phone`, `individual.phone`,
`Person.phone`): `0000000000` succeeds.
**High-risk simulation:** append `_high_risk` to `company.name` (e.g. `"MyCompany_high_risk"`).
**SMS verification code during test onboarding:** `000-000`.

---

## Sources

- https://docs.stripe.com/connect/accounts
- https://docs.stripe.com/connect/migrate-to-controller-properties
- https://docs.stripe.com/connect/accounts-v2
- https://docs.stripe.com/connect/hosted-onboarding
- https://docs.stripe.com/connect/embedded-onboarding
- https://docs.stripe.com/connect/get-started-connect-embedded-components
- https://docs.stripe.com/connect/supported-embedded-components/account-onboarding
- https://docs.stripe.com/connect/onboarding
- https://docs.stripe.com/connect/migrate-from-api-onboarding
- https://docs.stripe.com/connect/identity-verification
- https://docs.stripe.com/connect/required-verification-information
- https://docs.stripe.com/connect/handling-api-verification
- https://docs.stripe.com/acceptable-verification-documents
- https://docs.stripe.com/connect/testing
- https://docs.stripe.com/connect/testing-verification
- https://docs.stripe.com/connect/integration-recommendations
- https://docs.stripe.com/api/versioning
