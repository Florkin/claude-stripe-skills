# Stripe CLI essentials

For local development, webhook testing, and firing example events. Pinned API version context: `2026-06-24.dahlia`.

| Command | Syntax | Purpose |
|---|---|---|
| Login | `stripe login [flags]` | Connects the CLI to your Stripe account; persists a scoped key locally |
| Listen | `stripe listen --forward-to <host:port/path> [flags]` | Forwards live webhook events to a local endpoint for dev testing |
| Trigger | `stripe trigger <event> [flags]` | Fires a realistic example webhook event (built from real API objects) |
| Docs | `stripe docs` | Opens/reads Stripe docs in-terminal (CLI v1.43.3+) |

`stripe listen` flags:
- `--events <e1,e2,...>` — filter to specific event types.
- `--load-from-webhooks-api` — mirror your registered Dashboard endpoints.
- `--skip-verify` — bypass local HTTPS cert checks.

Example session:
```bash
stripe listen --forward-to localhost:4242/webhooks
stripe trigger payment_intent.succeeded
# or, for hosted checkout flows:
stripe trigger checkout.session.completed
```

`stripe listen` prints a webhook signing secret for the forwarded session — use it as the endpoint secret when verifying signatures locally (see **stripe-suite:webhooks**).

## UNVERIFIED

- `stripe samples` (scaffolding sample apps) exists as a CLI capability per the docs overview, but the exact `list` / `create` subcommand syntax was not on the fetched pages. Run `stripe samples --help` before documenting it as a first-class flow.

## Sources

- https://docs.stripe.com/stripe-cli
- https://docs.stripe.com/stripe-cli/use-cli
- https://docs.stripe.com/cli
