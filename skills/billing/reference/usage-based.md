# Usage-based / metered billing — Billing Meters

Pinned API version **`2026-06-24.dahlia`**. SDK-neutral (raw REST + one-line cross-SDK note). Shared rules (auth, idempotency, money, errors) live in **stripe-suite:integration** `../../integration/reference/foundations.md`.

**Billing Meters** are the current mechanism for usage-based billing — replace the deprecated `usage_records` model (see Migration below). Flow: create a **Meter** → attach a metered **Price** to it → report customer activity as **meter events** → Stripe aggregates events per billing period and puts the result on the next invoice.

> ⚠️ **Verified 2026-07 — the steer to Metronome is broader than "high volume".**
> `docs.stripe.com/billing/subscriptions/usage-based/recording-usage` states the Billing Meters approach
> "is suitable only if you are **already** billing your customers via Billing Meters. For a **new**
> integration, **including adding usage-based pricing to existing fixed-rate subscriptions**, use
> **Metronome** rather than building custom event recording infrastructure."
> That is not limited to high-volume/real-time cases — it covers new usage-based work generally.
> **Read this page as: the mechanics of an existing/legacy Billing Meters integration**, which remain
> accurate and API-driven. For a greenfield build, evaluate Metronome first
> (`docs.stripe.com/billing/usage-based`).
> Still **UNVERIFIED**: Metronome's own pricing/packaging and whether Billing Meters have a formal
> deprecation date — the recording-usage page states a recommendation, not an end-of-life.

---

## 1. Create a Meter

`POST /v1/billing/meters`

```bash
curl https://api.stripe.com/v1/billing/meters -u sk_test_...: \
  -d display_name="Search API Calls" \
  -d event_name=ai_search_api \
  -d "default_aggregation[formula]=sum" \
  -d "customer_mapping[type]=by_id" \
  -d "customer_mapping[event_payload_key]=stripe_customer_id" \
  -d "value_settings[event_payload_key]=value"
```

| Field | Notes |
|---|---|
| `display_name` | shown in Dashboard/invoices |
| `event_name` | the string every `meter_events` call must match to feed this meter |
| `default_aggregation.formula` | `sum` (add up `value` across the period — API calls, GB), `count` (number of events, ignore `value`), `last` (take the most recent event's `value` in the window — e.g. a gauge/seat count) |
| `customer_mapping.type` / `.event_payload_key` | how to find the customer in each event payload; `by_id` + `stripe_customer_id` is the default |
| `value_settings.event_payload_key` | which payload key holds the numeric value (default `value`) |
| `event_time_window` | optional; `null` by default |
| `status` | `active` (accepting events) → `inactive` (deactivated, historical only) |

Cross-SDK: stripe-node `stripe.billing.meters.create({...})` · stripe-php `$stripe->billing->meters->create([...])`.

## 2. Create a metered Price attached to the meter

```bash
curl https://api.stripe.com/v1/prices -u sk_test_...: \
  -H "Idempotency-Key: <uuid-v4>" \
  -d product=prod_xxx -d currency=usd \
  -d "recurring[usage_type]=metered" \
  -d "recurring[interval]=month" \
  -d "recurring[meter]=mtr_xxx" \
  -d "billing_scheme=tiered" -d "tiers_mode=graduated" \
  -d "tiers[0][up_to]=1000" -d "tiers[0][unit_amount]=0" \
  -d "tiers[1][up_to]=inf" -d "tiers[1][unit_amount]=2"
```

- `recurring.usage_type=metered` + `recurring.meter=<meter id>` is what links the Price to the Meter.
- Pricing shape is independent of metering: flat `unit_amount` per unit, or `tiered` (`graduated`/`volume`) for tiers like "first 1,000 free, then $0.02/unit". See `prices-and-products.md` for the tiering mechanics.
- Add this metered Price as one `items[]` entry on a subscription alongside a licensed (flat-fee) Price to bill "base fee + overage" on one subscription.

## 3. Report usage — meter events

`POST /v1/billing/meter_events`

```bash
curl https://api.stripe.com/v1/billing/meter_events -u sk_test_...: \
  -d event_name=ai_search_api \
  -d "payload[stripe_customer_id]=cus_xxx" \
  -d "payload[value]=25" \
  -d identifier=req_8f2a1c \
  -d timestamp=1750000000
```

| Param | Notes |
|---|---|
| `event_name` | **required**, must match a Meter's `event_name` |
| `payload` | **required** object — must include the meter's `customer_mapping.event_payload_key` (default `stripe_customer_id`) and `value_settings.event_payload_key` (default `value`) |
| `payload[value]` | **must be a string representing an integer** (`"25"`, not `25`) — ignored for `count` aggregation |
| `identifier` | optional idempotency key for the event itself (distinct from the `Idempotency-Key` header); auto-generated if omitted; uniqueness enforced over a rolling ~24h window — send your own to safely retry on network failure |
| `timestamp` | optional Unix time; must be within the **past 35 calendar days** and no more than **~5 minutes in the future**; defaults to now |

Cross-SDK: stripe-node `stripe.billing.meterEvents.create({...})` · stripe-php `$stripe->billing->meterEvents->create([...])`.

**Rate limit**: up to 1,000 events/second in livemode via this endpoint; higher throughput needs meter event *streams* (a separate, higher-throughput ingestion path) — **UNVERIFIED** exact stream API shape, confirm at `docs.stripe.com/api/billing/meter-event-stream` if you hit this ceiling.

## 4. Aggregation is asynchronous

Meter events are processed **asynchronously** — a reported event does not appear instantly in aggregated usage. Compiled totals and upcoming-invoice previews are **eventually consistent**, not real-time. Don't gate user-facing "your usage so far" displays on read-after-write from this endpoint without accounting for lag.

Query aggregated usage directly: `GET /v1/billing/meters/{id}/event_summaries` with `customer`, `start_time`, `end_time`, optional `value_grouping_window` (`hour`|`day` — for hourly, start/end must align to hour boundaries; for daily, to UTC day boundaries).

---

## Legacy `usage_records` — deprecated, migrate off

The older model (`POST /v1/subscription_items/{id}/usage_records`, tied directly to a subscription item with `action=increment`/`set`) is **deprecated**. Do not build new integrations on it. If migrating an existing integration: create equivalent Meters, point new/renewing metered Prices at them, and cut usage reporting over to `meter_events`. See `docs.stripe.com/billing/subscriptions/usage-based-legacy/migration-guide` for the step-by-step (**UNVERIFIED** exact cutover mechanics — the migration guide covers subscription-by-subscription timing, fetch it before running a live migration).

---

## Gotchas

- **`value` must be a string.** Sending a JSON/form integer for `payload[value]` is a common integration bug.
- **35-day / 5-minute timestamp window.** Backfilling older usage or reporting far-future events fails — batch-import old data via the Dashboard CSV or S3 bulk-import paths instead (`docs.stripe.com/billing/subscriptions/usage-based/recording-usage-in-bulk*`).
- **Aggregation lag** — never assume a `meter_events` call is reflected in the very next invoice preview call.
- **One Price ↔ one Meter.** To bill two different usage dimensions (e.g. API calls *and* GB stored), create two Meters and two metered Prices, both as items on the same subscription.
- **`count`/`last` ignore or reinterpret `value`** — `count` just tallies events (still send `value`, it's unused for math); `last` takes the most recent event's value in the period, useful for "current seat count" style gauges rather than cumulative usage.

---

## Sources

- https://docs.stripe.com/api/billing/meter
- https://docs.stripe.com/api/billing/meter/create
- https://docs.stripe.com/api/billing/meter/object
- https://docs.stripe.com/api/billing/meter-event
- https://docs.stripe.com/api/billing/meter-event/create
- https://docs.stripe.com/api/billing/meter-event-summary
- https://docs.stripe.com/api/billing/meter-event-summary/list
- https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage
- https://docs.stripe.com/billing/subscriptions/usage-based/analytics
- https://docs.stripe.com/billing/subscriptions/usage-based-legacy/migration-guide
