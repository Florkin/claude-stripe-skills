# Products & Prices

Pinned API version **`2026-06-24.dahlia`**. SDK-neutral (raw REST + one-line cross-SDK note). Shared rules (auth, idempotency, money model) live in **stripe-suite:integration** `../../integration/reference/foundations.md`.

A **Product** is a thing you sell; a **Price** is how a Product is billed (amount, currency, interval, model). One Product can have many Prices.

---

## Design rule — Products vs Prices

From the docs: *"If two options appear as different rows on your pricing page, they must be different products. If they're the same row billed at a different interval (monthly vs annual), they're different prices on one product."*

- Example: a SaaS with **3 tiers × 2 intervals** = **3 Products**, each with **2 Prices** (monthly + annual).

---

## Create a Product

`POST /v1/products`

| Param | Notes |
|---|---|
| `name` | **required** |
| `id` | optional; setting a readable id (e.g. `prod_pro`) aids debugging |
| `description` | ignored in Quotes/Subscriptions/Invoices displays |
| `images` | ignored in Quotes/Subscriptions/Invoices displays |
| `tax_code` | Stripe Tax product tax code |
| `default_price` | id of the Price to use by default |

```bash
curl https://api.stripe.com/v1/products -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d name="Pro plan"
```
Cross-SDK: stripe-php `$stripe->products->create([...])` · stripe-node `stripe.products.create({...})` · stripe-python `stripe.Product.create(...)`.

---

## Create a Price

`POST /v1/prices`

| Param | Notes |
|---|---|
| `product` | **required** (or `product_data` to inline-create one — see below) |
| `currency` | **required** |
| `unit_amount` | integer, smallest currency unit (e.g. `2000` = $20.00) |
| `unit_amount_decimal` | string, up to 12 decimal places — for sub-cent per-unit pricing |
| `billing_scheme` | `per_unit` (default) or `tiered` |
| `type` | `one_time` or `recurring` (set `recurring` to make it recurring) |
| `recurring[interval]` | `day` \| `week` \| `month` \| `year` |
| `recurring[interval_count]` | e.g. `interval=month, interval_count=3` = quarterly. **Max recurring period 3 years.** |
| `recurring[usage_type]` | `licensed` (default, fixed qty) or `metered` (usage-based) |
| `recurring[meter]` | Billing Meter id — required when `usage_type=metered` (see `usage-based.md`) |
| `tax_behavior` | `inclusive` \| `exclusive` \| `unspecified` |

```bash
# Recurring, $20.00/month, licensed
curl https://api.stripe.com/v1/prices -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d product=prod_xxx -d currency=usd -d unit_amount=2000 \
  -d "recurring[interval]=month"
```

### Price object — key fields

`id`, `product`, `unit_amount`, `unit_amount_decimal`, `currency`, `billing_scheme`, `type`, `active`, `recurring{interval, interval_count, usage_type, meter}`, `tiers[]`, `tiers_mode`.

Tier object: `up_to` (bracket upper bound, or `inf`), `unit_amount` / `unit_amount_decimal`, `flat_amount` / `flat_amount_decimal`.

---

## Pricing models

| Model | How it works | Setup |
|---|---|---|
| **Flat-rate** | Fixed amount per interval | `billing_scheme=per_unit`, `unit_amount` |
| **Graduated tiered** | Each bracket priced at its own rate (e.g. units 1–100 @ $0.10, 101+ @ $0.08 — a 150-unit bill charges 100×$0.10 + 50×$0.08) | `billing_scheme=tiered`, `tiers_mode=graduated`, `tiers[]` |
| **Volume tiered** | Whole quantity priced at the single tier it lands in (e.g. 1–50 @ $10 each, 51+ @ $8 each — 60 units = 60×$8) | `billing_scheme=tiered`, `tiers_mode=volume`, `tiers[]` |
| **Usage-based (metered)** | Billed by reported consumption | `recurring.usage_type=metered` + a Billing Meter — see `usage-based.md` |

### Inline / custom pricing (`price_data`)

Instead of a pre-created Price you can pass `price_data` at transaction time (Checkout Sessions, Subscriptions, Invoices only — **not** Payment Links). This creates a **temporary Price** not visible in the Dashboard. Note: a `product_data`-created Product **is permanent** even though the Price is ephemeral.

---

## Immutability — how to "change a price"

Prices are **immutable**. You cannot mutate `unit_amount` on an existing Price.

1. **Create a new Price** with the new amount.
2. **Archive the old Price**: `POST /v1/prices/{id}` `active=false`.
3. Point `default_price` (and any subscriptions you want to migrate) at the new Price.

Products archive the same way: `POST /v1/products/{id}` `active=false`. **Deletion** is only allowed for unused Prices, and for Products with no Prices; otherwise archive.

---

## Compatibility matrix (where each capability works)

| Capability | Checkout | Payment Links | Quotes | Subscriptions | Invoices |
|---|---|---|---|---|---|
| Tiered pricing | ✅ | ❌ | ✅ | ✅ | ✅ |
| Usage-based (metered) | ✅ | ❌ | ✅ | ✅ | ✅ |
| Multi-currency Price | ✅ | ✅ | ignored | ✅ | ignored |
| Customer-selected Price (qty/option) | ✅ | ✅ | — | — | — |

Other display gotchas:
- Product/Price `images` and `description` are **ignored** in Quotes, Subscriptions, and Invoices displays.
- In a single subscription, recurring Prices must share `recurring.interval` **unless** you use Flexible Billing mode (mixed intervals).

---

## Sources

- https://docs.stripe.com/products-prices/how-products-and-prices-work
- https://docs.stripe.com/products-prices/manage-prices
- https://docs.stripe.com/api/prices/object
- https://docs.stripe.com/api/prices
