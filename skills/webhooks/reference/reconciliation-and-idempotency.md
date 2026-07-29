# Reconciliation and idempotency

Webhooks are **at-least-once** delivery: the same event can arrive more than once, in more than one
distinct `Event` object, and not necessarily in the order it happened. This file covers the processing
pattern that makes that safe, plus how to treat the API as the source of truth when the payload alone
isn't enough. Pinned API version context: `2026-06-24.dahlia`.

## Why duplicates happen

- **Automatic retries.** A non-2xx response, or a response that's too slow, is a delivery failure to
  Stripe — it retries. Live mode retries for **up to 3 days with exponential backoff**; test mode retries
  a few times over a few hours. Both are visible in the endpoint's Event Deliveries log.
- **Manual resend overlapping a retry.** Resending an event (Dashboard, up to 15 days; CLI
  `stripe events resend`, up to 30 days) does **not** cancel Stripe's automatic retry schedule. The
  original retry and your manual resend can both land.
- **Two distinct Event objects for one occurrence.** In some cases Stripe generates and sends two
  separate `Event` objects for what is conceptually the same occurrence. `event.id` alone may not catch
  this — cross-check the affected resource id (`event.data.object.id`) plus `event.type` when dedupe
  logic needs to be airtight.
- **Multiple endpoints, one account.** If more than one event destination is registered, each gets its
  own delivery/retry lifecycle — don't assume "delivered once" just because one endpoint saw it once.

## The idempotent-processing pattern

Track processing state per `event.id`, not just a boolean "seen/unseen" — a crash mid-processing needs to
be distinguishable from "already fully applied," otherwise a retry either double-applies side effects or
gets silently dropped before finishing.

```
on receive(event):
  verify signature                                   → 400 and stop on failure
  return 2xx immediately                              → ack before any real work
  enqueue event for background processing

on process(event):
  if is_processing_or_processed(event.id):
    log "skipping duplicate", stop                    → still ack 2xx, just no-op
  else:
    mark_as_processing(event.id)
    run business logic for event.type
    persist side effects + mark_as_processed(event.id) → same transaction/atomic unit
```

- `mark_as_processing` / `mark_as_processed` live in your own store (a table with a unique constraint on
  `event.id`, or equivalent) — Stripe does not provide this for you.
- Marking "processed" must be **atomic with the side effect** (e.g. same DB transaction as "grant
  access"). If they can diverge, a crash between them reintroduces the exact race idempotency was meant
  to close.
- Always return 200 for a duplicate you've chosen to skip — that's what stops the retry loop, not
  silence.
- **Return 2xx before the complex logic**, not after: run the queue/mark_as_processing hand-off ahead of
  slow work (accounting sync, emails, ERP calls). Stripe explicitly recommends asynchronous handling —
  processing synchronously risks timeouts and scaling problems during traffic spikes (e.g. month-end
  subscription renewals firing a burst of `invoice.*` events at once).

## Out-of-order delivery

**Stripe does not guarantee delivery in generation order.** Creating a subscription can emit
`customer.subscription.created`, `invoice.created`, `invoice.paid`, `charge.created` in any relative
order. Design handlers so correctness doesn't depend on "the events I need already arrived in the right
sequence":

- Never gate business logic on "event A must have been processed before event B." If B implies A should
  exist, **fetch A from the API** instead of waiting/hoping for it.
- Diff `data.previous_attributes` on `*.updated` events rather than assuming what changed based on
  arrival order.
- Design idempotency keys/dedupe around the resource id + event type, not "the Nth event I've seen for
  this resource."

## Reconciling against the API (source of truth)

A webhook payload is a *trigger*, not gospel — by the time you read `data.object`, the actual resource
may have moved on (another update landed, or you're handling events out of order). For any consequential
action (grant access, ship goods, mark paid), re-fetch the object:

```
GET /v1/invoices/{id}
GET /v1/charges/{id}
GET /v1/subscriptions/{id}
```

Concretely: if `invoice.paid` arrives before you've seen `customer.subscription.created` for the same
customer, retrieve the `invoice`, `charge`, and `subscription` objects directly via the API rather than
waiting for their events — this is Stripe's own documented recovery path for "missing" related objects.

This is **mandatory** for thin events (no embedded snapshot — you must call back into the API to get any
state at all; see event-types-map.md §"Thin vs snapshot") and **recommended** for snapshot
events feeding a consequential/irreversible action.

## Recovering from an outage — bulk backfill

If your endpoint was down (deploy, incident) and may have missed deliveries, don't rely solely on
Stripe's retry window — actively list what failed:

```bash
curl -G https://api.stripe.com/v1/events \
  -u "<secret_key>:" \
  -d ending_before=evt_XXXX \
  -d "types[]=payment_intent.succeeded" \
  -d "types[]=payment_intent.payment_failed" \
  -d delivery_success=false
```

- `ending_before` — the event id sent just before the endpoint became unavailable; combine with
  auto-pagination to walk forward in chronological order.
- `types[]` — narrow to the event types you actually handle.
- `delivery_success=false` — only events that failed delivery to at least one destination.
- **Only the last 30 days of events are available** via the Events API — this is also the outer bound
  for `stripe events resend`.
- Feed each returned event through the **same** `is_processing_or_processed` / idempotent pipeline used
  for live delivery — a backfill is just another source of (duplicate-prone) events, not a special case.

## Known reconciliation trap — Stripe Tax silent failure

`invoice.finalization_failed` with `automatic_tax.status = requires_location_inputs` leaves a
subscription `active` with **no invoice ever collected** — nothing before that point looked like an
error to a naive handler watching only for `invoice.payment_failed`. Reconciliation logic should also
scan for invoices stuck un-finalized (inspect `last_finalization_error`), not just failed payments on
invoices that did finalize. See ../SKILL.md gotchas and event-types-map.md.

## Checklist

- [ ] Dedupe store keyed on `event.id`, with a `processing` state distinct from `processed` (not just a
      seen/unseen boolean).
- [ ] "Mark processed" is atomic with the side effect it guards.
- [ ] Handler never assumes event arrival order; re-fetches related objects instead.
- [ ] Consequential actions re-fetch the resource via the API rather than trusting the payload verbatim.
- [ ] Duplicate detection also covers "two distinct Event objects, same underlying occurrence" — not
      `event.id` alone when that matters.
- [ ] Outage recovery path: `GET /v1/events?delivery_success=false&...` backfill, not just hoping retries
      catch everything within the 3-day/30-day windows.
- [ ] Reconciliation sweep checks for stuck/un-finalized invoices, not only explicit failure events.

## Sources

- https://docs.stripe.com/webhooks
- https://docs.stripe.com/webhooks/process-undelivered-events
- https://docs.stripe.com/api/events/list
- https://docs.stripe.com/cli/events/resend
