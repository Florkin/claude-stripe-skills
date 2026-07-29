# Testing webhooks with the Stripe CLI

Local dev loop for webhooks: tunnel real events to `localhost` without registering a public endpoint,
fire example events on demand, and replay past deliveries. Pinned API version context: `2026-06-24.dahlia`.

## Setup — one-time per machine

```bash
stripe login          # opens a browser, links the CLI to your account, persists a scoped key locally
```

## The local dev loop

**1. Forward events to your local endpoint:**

```bash
stripe listen --forward-to localhost:4242/webhooks/stripe
```

Prints a webhook signing secret scoped to this CLI session:

```
> Ready! Your webhook signing secret is whsec_abcdefg1234567...
```

- Use **this** `whsec_...` as your endpoint secret while testing locally — it is **different** from any
  Dashboard event destination's secret. Never cross-use CLI vs Dashboard secrets (see ../SKILL.md gotchas).
- The secret does **not** change between restarts of the same `listen` invocation.
- Default: forwards **all** snapshot event types (`--events [*]`).

**2. Fire a realistic example event, built from real API objects:**

```bash
stripe trigger payment_intent.succeeded
stripe trigger checkout.session.completed
```

`stripe trigger` works by issuing real HTTP requests against the Stripe API — it actually creates the
underlying objects, so triggering one event can **cascade** into others (e.g. `payment_intent.succeeded`
also fires `payment_intent.created`). Treat trigger output as a live-ish integration test, not a mock.

**3. Iterate**: edit your handler, re-trigger, repeat. `stripe listen` stays running throughout.

## `stripe listen` — key flags

| Flag | Purpose |
|---|---|
| `-f, --forward-to <url>` | Forward **snapshot** events here; returns a signing secret. |
| `--forward-thin-to <url>` | Forward **thin** events here; returns a (separate) signing secret. |
| `-c, --forward-connect-to <url>` | Forward Connect (connected-account-scoped) snapshot events; defaults to the same URL as `--forward-to` if unset. |
| `--forward-thin-connect-to <url>` | Same, for thin Connect events. |
| `-e, --events <e1,e2,...>` | Filter snapshot events to specific types. Default `[*]` (all). |
| `--thin-events <e1,e2,...>` | Enable specific thin events; use `*` for all. **Thin events are opt-in** — omit and you'll only ever see snapshot events. |
| `-a, --load-from-webhooks-api` | Mirror the event types configured on your registered Dashboard/API event destinations, instead of listening to everything. |
| `--skip-verify` | Skip TLS certificate verification on the local endpoint (self-signed certs during dev). |
| `--print-secret` | Print only the signing secret and exit (useful for scripting `.env` population). |
| `-l, --latest` | Receive events shaped by the latest API version instead of your account default. |
| `--live` | Use live mode instead of test mode (rare for local dev — you're tunneling *real* live traffic). |
| `-H, --headers "K:V, K:V"` | Attach custom headers to forwarded snapshot requests. |

Filter to just what you're debugging:

```bash
stripe listen --events payment_intent.succeeded,payment_intent.payment_failed \
  --forward-to localhost:4242/webhooks/stripe
```

Listen for snapshot and thin events simultaneously, forwarding each family to its own route:

```bash
stripe listen \
  --forward-to localhost:4242/webhooks/stripe \
  --forward-thin-to localhost:4242/webhooks/stripe/thin \
  --thin-events "*"
```

Connect-scoped forwarding (connected-account events vs platform events go to different local routes):

```bash
stripe listen --forward-to localhost:4242/webhooks/stripe \
  --forward-connect-to localhost:4242/webhooks/stripe/connect
```

## `stripe trigger` — key flags

```bash
stripe trigger <event> [--stripe-account <acct_id>] \
  [--override <resource>:<path>=<value>] [--add <resource>:<path>=<value>] \
  [--remove <resource>:<path>] [--skip <param>] [--edit]
```

| Flag | Purpose |
|---|---|
| `--stripe-account <acct_id>` | Send as a connected account (sets the `Stripe-Account` header) — use to test Connect-scoped delivery. |
| `--override <resource>:<path>=<value>` | Override a field on the generated resource before triggering. Supports array indexing, e.g. `checkout_session:line_items[0].quantity=10`. |
| `--add` / `--remove <resource>:<path>` | Add or strip a field from the generated resource. |
| `--skip <param>` | Skip a specific step of the trigger fixture. |
| `--edit` | Open the underlying trigger fixture in your `$EDITOR` before firing (mutually exclusive with `--override`/`--add`/`--remove`/`--skip`). |

```bash
stripe trigger checkout.session.completed \
  --override "checkout_session:customer.email=test@example.com"

stripe trigger account.updated --stripe-account acct_XXXX   # Connect-scoped
```

List every triggerable event name: `stripe trigger --help`.

## Resending a past event

Two independent replay paths, with different windows:

```bash
# CLI — up to 30 days after the event was created
stripe events resend evt_XXXX --webhook-endpoint=we_XXXX [--live]
```

- Dashboard: open the event → **Resend** button → works up to **15 days** after creation.
- CLI: `stripe events resend` → works up to **30 days** after creation, targets a specific
  `we_...` event destination.
- **Manual resend does not cancel Stripe's automatic retry schedule.** If the original delivery is still
  mid-retry, both the retry and your manual resend can land — your handler's idempotency (dedupe on
  `event.id`) is what keeps this safe, not the resend mechanism. See
  reconciliation-and-idempotency.md.

## Recovering from an outage (bulk backfill)

`stripe trigger`/`listen` cover single-event testing. To backfill everything your endpoint missed while
it was down, list undelivered events via the API (`GET /v1/events` with `delivery_success=false`,
`types[]=...`, `ending_before=<evt_id_before_outage>`) and replay/process them programmatically — the CLI
has no bulk-backfill subcommand for this. Full pattern in
reconciliation-and-idempotency.md.

## Gotchas specific to CLI testing

- **CLI secret ≠ Dashboard secret.** Swapping them is the #1 cause of "No signatures found matching" in
  local dev. Always use the `whsec_...` printed by the currently-running `stripe listen`.
- **Thin events are opt-in.** If you only pass `--forward-to`/`--events`, you will never see a thin
  event locally even if your endpoint is configured to receive them — add `--forward-thin-to` and
  `--thin-events`.
- **`stripe trigger` has real side effects.** It creates live objects in test mode (a real test-mode
  PaymentIntent, Invoice, etc.) — don't be surprised to find them in the Dashboard afterward.
- Retry cadence differs by mode: **test mode** retries a few times over a few hours; **live mode**
  retries for **up to 3 days with exponential backoff**. Local `stripe listen` sessions don't exercise
  the live-mode schedule — test that behavior via the Dashboard's Event Deliveries log on a real
  endpoint, not the CLI tunnel.

## Sources

- https://docs.stripe.com/cli/listen
- https://docs.stripe.com/cli/trigger
- https://docs.stripe.com/stripe-cli/triggers
- https://docs.stripe.com/stripe-cli/use-cli
- https://docs.stripe.com/cli/events/resend
- https://docs.stripe.com/webhooks
- https://docs.stripe.com/webhooks/process-undelivered-events
