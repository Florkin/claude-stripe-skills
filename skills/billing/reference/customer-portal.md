# Customer Portal — self-service subscription management

Pinned API version **`2026-06-24.dahlia`**. SDK-neutral (raw REST + one-line cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration** `../../integration/reference/foundations.md`.

The Customer Portal is a Stripe-hosted page where subscribers manage their own billing: update payment method, view/download invoices, switch plans, cancel. You build zero UI for it — you create a **Configuration** (what's allowed) and a **Session** (a single customer's short-lived visit), then redirect.

---

## Two-step integration

### 1. Configuration — what customers are allowed to do

`POST /v1/billing_portal/configurations` (or set the **default** configuration once from the Dashboard — Settings → Billing → Customer portal — and skip step 1 entirely for a simple integration).

```bash
curl https://api.stripe.com/v1/billing_portal/configurations -u sk_test_...: \
  -d "features[customer_update][enabled]=true" \
  -d "features[customer_update][allowed_updates][]=email" \
  -d "features[customer_update][allowed_updates][]=address" \
  -d "features[invoice_history][enabled]=true" \
  -d "features[payment_method_update][enabled]=true" \
  -d "features[subscription_cancel][enabled]=true" \
  -d "features[subscription_cancel][mode]=at_period_end" \
  -d "features[subscription_update][enabled]=true" \
  -d "features[subscription_update][default_allowed_updates][]=price" \
  -d "features[subscription_update][default_allowed_updates][]=quantity" \
  -d "features[subscription_update][products][0][product]=prod_xxx" \
  -d "features[subscription_update][products][0][prices][]=price_xxx"
```

| Feature | Key knobs |
|---|---|
| `customer_update` | `enabled`, `allowed_updates[]` (`address`\|`email`\|`name`\|`phone`\|`shipping`\|`tax_id`) |
| `invoice_history` | `enabled` — lets the customer list/download past invoices |
| `payment_method_update` | `enabled`, optional `payment_method_configuration` |
| `subscription_cancel` | `enabled`, `mode` (`at_period_end`\|`immediately`), `proration_behavior`, `cancellation_reason.enabled` + `options[]` (`too_expensive`, `missing_features`, `switched_service`, `unused`, `customer_service`, `too_complex`, `low_quality`, `other`) |
| `subscription_update` | `enabled`, `default_allowed_updates[]` (`price`\|`quantity`\|`promotion_code`), `products[]` (max 10; each `{product, prices[]}` — the *only* plans customers may switch to), `proration_behavior`, `billing_cycle_anchor` (`now`\|`unchanged`), `schedule_at_period_end.conditions[]` (defer downgrades that would `decreasing_item_amount`/`shortening_interval` to period end instead of applying immediately) |

Also settable: `business_profile` (`headline`, `privacy_policy_url`, `terms_of_service_url`), `default_return_url`, `login_page.enabled` (a portal login page customers can reach directly without you creating a session), `name`.

**Test-mode and live-mode configurations are entirely separate.** Editing one does not affect the other — configure (or edit in the Dashboard) in both.

Cross-SDK: stripe-node `stripe.billingPortal.configurations.create({...})` · stripe-php `$stripe->billingPortal->configurations->create([...])`.

### 2. Session — one customer's visit

`POST /v1/billing_portal/sessions`

```bash
curl https://api.stripe.com/v1/billing_portal/sessions -u sk_test_...: \
  -d customer=cus_xxx \
  --data-urlencode "return_url=https://example.com/account"
```

| Param | Notes |
|---|---|
| `customer` | **required** (unless using Accounts v2 `customer_account`) |
| `return_url` | where the customer lands after leaving the portal — **required unless** `default_return_url` is set on the configuration |
| `configuration` | which Configuration to use; omit to use the account/test-mode default |
| `flow_data` | jump straight into a specific in-portal flow instead of the portal homepage (see below) |
| `locale` | IETF language tag to force portal display language |
| `on_behalf_of` | Connect: account to run this session for |

Response: `id` (`bps_...`), `url` (the one-time link — redirect the customer to it immediately, server-side generated, do not cache), `customer`, `return_url`, `configuration`, `livemode`, `created`. Sessions are **short-lived**; regenerate a fresh one on each "Manage billing" click rather than storing the `url`.

Cross-SDK: stripe-node `stripe.billingPortal.sessions.create({...})` · stripe-php `$stripe->billingPortal->sessions->create([...])` · stripe-python `stripe.billing_portal.Session.create(...)`.

### Deep-link into a specific flow

`flow_data.type` skips the portal homepage and opens directly on:

| `flow_data.type` | Required nested object | Use |
|---|---|---|
| `subscription_cancel` | `subscription_cancel.subscription` (+ optional `retention.type=coupon_offer` with `retention.coupon_offer.coupon`) | "Cancel" link/button that opens straight to cancellation, optionally offering a retention coupon first |
| `subscription_update` | `subscription_update.subscription` | Jump to the plan-change screen for one subscription |
| `subscription_update_confirm` | `subscription_update_confirm.subscription` + `items[]` (max 1, `{id, price, quantity}`) + optional `discounts[]` | Pre-fill a specific plan change and land on the confirm screen |
| `payment_method_update` | — | Jump to "update payment method" |

`flow_data.after_completion.type` controls what happens once the flow finishes: `hosted_confirmation` (custom message, max 500 chars, shown in-portal), `portal_homepage`, or `redirect` (to `after_completion.redirect.return_url`).

---

## Minimal flow

1. (Once) Configure features — Dashboard or `POST /v1/billing_portal/configurations`.
2. On "Manage billing" click, server creates a session for the logged-in customer's `cus_id` and redirects to `session.url`.
3. Customer self-serves: updates card, views invoices, changes plan (within the `products[]` allow-list), cancels.
4. **You never see these changes synchronously** — the portal calls the Subscriptions/Invoices/PaymentMethods APIs on the customer's behalf. React to the resulting webhooks (`customer.subscription.updated`, `customer.subscription.deleted`, `payment_method.attached`/`detached`, `customer.updated`) exactly as you would for API-driven changes. See **stripe-suite:webhooks**.
5. Customer clicks "Return to \<business\>" → lands on `return_url`.

---

## Gotchas

- **`return_url` is mandatory** unless `default_return_url` is set on the configuration — session creation errors without one.
- **Test vs live configurations are independent.** A feature enabled in test mode is not automatically enabled in live mode.
- **Plan-switch targets are an explicit allow-list** (`subscription_update.products[]`, max 10 products) — customers can only move between prices you've listed, not your entire catalogue.
- **Session URLs are single-use / short-lived.** Don't persist and reuse one across page loads; create a new session per visit.
- **Portal actions are still just API calls under the hood** — proration, trial handling, and status transitions follow the same rules as `subscriptions.md`. `proration_behavior`/`billing_cycle_anchor` on the configuration control that behavior for portal-initiated changes the same way the request param does for API-initiated ones.
- **Authenticate the visitor before creating a session** — a portal session for `customer=cus_xxx` gives full self-service access to that customer's billing; only issue one to a request you've verified belongs to that customer.

---

## Testing

- Dashboard: open a test-mode customer → **Actions → Open customer portal** to preview without writing code.
- API: create a session with a test-mode `sk_test_...` key and a `cus_...` from that same test-mode account key.
- Verify the webhooks side (`customer.subscription.updated`, `.deleted`, `payment_method.attached`) fire correctly for portal-driven changes — see `../../integration/reference/testing.md` in **stripe-suite:integration** for `stripe listen`/`stripe trigger`.

---

## Sources

- https://docs.stripe.com/customer-management
- https://docs.stripe.com/customer-management/integrate-customer-portal
- https://docs.stripe.com/api/customer_portal/sessions
- https://docs.stripe.com/api/customer_portal/sessions/create
- https://docs.stripe.com/api/customer_portal/sessions/object
- https://docs.stripe.com/api/customer_portal/configurations
- https://docs.stripe.com/api/customer_portal/configurations/create
- https://docs.stripe.com/api/customer_portal/configurations/object
