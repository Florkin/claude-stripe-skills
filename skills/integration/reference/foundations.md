# Stripe foundations (cross-cutting)

Pinned API version: **`2026-06-24.dahlia`**. These rules apply to every route (Payments, Billing, Connect, Terminal, Webhooks). SDK-neutral: raw REST plus a one-line cross-SDK note.

---

## 1. API version pinning

- Pinned version for this skill set: **`2026-06-24.dahlia`** (major release "Dahlia", monthly release dated `2026-06-24`).
- Two tiers: **major releases** (named, e.g. Acacia → Dahlia) carry **breaking** changes; **monthly releases** under the same major name are **backward-compatible** only.
- Override the version per request via the `Stripe-Version` header:
  ```
  curl https://api.stripe.com/v1/... -H "Stripe-Version: 2026-06-24.dahlia"
  ```
- SDK behaviour differs:
  - Strongly-typed SDKs (stripe-java / go / dotnet) are **fixed** to the version shipped with the SDK release — change the version by changing the SDK version.
  - Flexible/modern SDKs (stripe-ruby v9+, stripe-python v6+, stripe-php v11+, stripe-node v12+) default to their release-time version but **can override** it.
  - Older SDK majors fall back to the account's dashboard-pinned default.
- **Webhook endpoints pin their own API version** at creation time — verify it matches what your integration expects, independent of your SDK/API pin.

Source: https://docs.stripe.com/api/versioning

---

## 2. Auth model — key types

| Key type | Prefix | Where used | Notes |
|---|---|---|---|
| Publishable | `pk_` | Client-side (browser/mobile) to init Stripe.js/SDKs | Safe to expose; cannot create charges or read account data on its own |
| Secret | `sk_` | Server-side **only** | Full account privileges; Stripe steers new integrations toward restricted keys instead |
| Restricted (RAK) | `rk_` | Server-side **only** | Scoped per-resource (Read / Write / None), set in the Dashboard at creation; recommended default for new server-side integrations to cap blast radius if leaked |

- **Test vs live:** every key is test-mode (`pk_test_` / `sk_test_` / `rk_test_`) or live-mode (`pk_live_` / `sk_live_` / `rk_live_`). Never mix modes in one request. Test mode simulates card networks (no real money) and returns fictional test objects; live mode moves real money.
- Secret/restricted keys: never ship client-side; store in a secret vault or env vars; never commit to source control; custom keys are shown once at creation — copy immediately.
- Access policies (RAK/secret keys) can further restrict by IP/CIDR, ASN, country, and block known VPN/proxy/Tor sources.
- Cross-SDK auth: stripe-php `new \Stripe\StripeClient($secret_key)` · stripe-node `new Stripe(secretKey)` · stripe-python `stripe.api_key = secret_key` · raw REST → HTTP Basic auth with the key as username, empty password (`-u sk_test_...:`).

Sources: https://docs.stripe.com/keys · https://docs.stripe.com/keys/restricted-api-keys · https://docs.stripe.com/keys-best-practices

---

## 3. Idempotency keys

- Add header `Idempotency-Key: <random-string>` to **write requests** (POST) that create/mutate state (PaymentIntent, Charge, Customer, …). GET/DELETE are naturally idempotent and don't need one.
- Stripe caches the **first response** for a given key and replays it on retry instead of re-executing — the safe way to retry after a network timeout / ambiguous failure.
- Cache lifetime: **24h+**, after which the key may be pruned and a retry becomes a fresh request.
- Key generation: V4 UUIDs or any random string with enough entropy; max length **255 chars**; never derive the key from sensitive data (email, PII).
- A reused key with **different request parameters** returns an idempotency error (**HTTP 409**) rather than silently reusing the cached result. Validation errors and concurrent in-flight conflicts are not cached, so those are always safely retryable as-is.
- Raw example:
  ```
  curl https://api.stripe.com/v1/customers \
    -u sk_test_...: \
    -H "Idempotency-Key: <uuid-v4>" \
    -d description="Customer X"
  ```
- Cross-SDK: stripe-php / node / python / ruby accept an `idempotency_key` (or `idempotencyKey`) request-option alongside the call rather than a raw header.

Source: https://docs.stripe.com/api/idempotent_requests

---

## 4. Money / amount model

- All amounts are **integers in the smallest unit** of the currency — no decimals, no floats.
  - USD: $10.99 → `amount: 1099`.
- **Zero-decimal currencies** (pass as-is, no ×100): **JPY, KRW** are the ones most integrations hit (practical minimum ~50 units). This is **not the full list** — Stripe's zero-decimal set is longer; always read `docs.stripe.com/currencies` before adding a currency rather than assuming 2 decimals.
- **Special-cased with two implied zero decimals** (`amount` must be a multiple of 100): **ISK, UGX** — e.g. 5 ISK → `amount: 500`.
- **HUF and TWD** are treated as zero-decimal specifically for **payouts** (manual transfers must be multiples of 100) even though they are 2-decimal for charges — don't assume charge/payout symmetry.
- Confirm currency-specific minimums/decimal rules at `docs.stripe.com/currencies` before hardcoding a new currency.

Source: https://docs.stripe.com/currencies

---

## 5. Error handling

HTTP status codes:

| Code | Meaning |
|---|---|
| 2xx | Success |
| 400 | Bad request — missing/invalid params |
| 401 | Unauthorized — no/invalid API key |
| 402 | Request failed — valid params, operation itself failed (e.g. card declined) |
| 403 | Forbidden — key lacks permission |
| 404 | Resource not found |
| 409 | Conflict — idempotency key reused with mismatched params |
| 424 | Failed dependency — third-party (e.g. bank) failure |
| 429 | Rate limited |
| 5xx | Stripe-side error (rare) |

Error object fields: `type`, `code`, `message` (safe to surface to end users), `param` (offending field), `decline_code` (issuer's reason), `advice_code` (how to proceed on issuer declines), `charge` (failed charge id), `doc_url`.

Error `type` categories:
- `api_error` — rare, Stripe-side.
- `card_error` — most common; card can't be charged.
- `idempotency_error` — Idempotency-Key reused with different params.
- `invalid_request_error` — bad params / malformed request.

**Always branch on `error.type` / `error.code`**, not on the HTTP status alone or on `message` text (`message` is for humans, not program logic).

Source: https://docs.stripe.com/api/errors

---

## Sources

- https://docs.stripe.com/api/versioning
- https://docs.stripe.com/keys
- https://docs.stripe.com/keys/restricted-api-keys
- https://docs.stripe.com/keys-best-practices
- https://docs.stripe.com/api/idempotent_requests
- https://docs.stripe.com/currencies
- https://docs.stripe.com/api/errors
