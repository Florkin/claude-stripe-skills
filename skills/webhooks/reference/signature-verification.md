# Signature verification (`Stripe-Signature`)

Pinned API version: `2026-06-24.dahlia`. Every legitimate webhook delivery carries a `Stripe-Signature`
header. Verifying it proves the payload came from Stripe and hasn't been replayed. Do this **before**
reading or trusting the body.

## Header format

```
Stripe-Signature: t=1492774577,
  v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd,
  v0=6ffbb59b...
```

(Sent as one line; wrapped here for readability.)

| Element | Meaning |
|---|---|
| `t=` | Unix timestamp when Stripe signed the event. |
| `v1=` | HMAC-SHA256 signature — **the one to verify in production**. |
| `v0=` | Legacy/test scheme — **ignore in production code**. |

There can be multiple `v1` values (e.g. during a secret rotation) — a match against any one is valid.

## Signing secret (`whsec_...`)

- Prefix `whsec_`. Obtained from the Dashboard endpoint settings ("reveal secret"), or printed by
  `stripe listen` on startup.
- **The CLI secret and the Dashboard endpoint secret are different.** The `stripe listen` secret is
  scoped to that CLI session/tunnel. Never cross-use them: use the CLI secret for CLI-forwarded local
  testing, the Dashboard secret for the real registered endpoint.
- Store it in a secret vault / env var; never commit it.

## Verify with the SDK helper (recommended)

```
constructEvent(requestBody, signatureHeader, endpointSecret[, tolerance])
```

- `requestBody` — the **raw, unmodified, UTF-8 body exactly as received** (string or bytes). Not a
  re-serialized object.
- `signatureHeader` — the exact `Stripe-Signature` header value, unmodified.
- `endpointSecret` — the `whsec_...` matching the endpoint (or CLI session) that sent this request.
- Returns a verified `Event` on success; throws on failure → respond HTTP 400 and process nothing.

Cross-SDK:

| SDK | Call |
|---|---|
| stripe-node | `stripe.webhooks.constructEvent(body, sig, secret)` |
| stripe-python | `stripe.Webhook.construct_event(payload, sig_header, secret)` |
| stripe-php | `\Stripe\Webhook::constructEvent($payload, $sig_header, $secret)` |
| stripe-ruby | `Stripe::Webhook.construct_event(payload, sig_header, secret)` |
| raw REST | manual HMAC-SHA256 (below) |

## Manual verification algorithm (no SDK helper)

1. Parse the header: split on `,`, then each part on `=`, to extract `t` and `v1`.
2. Build the signed payload string: `signed_payload = "{t}.{raw_request_body}"` (timestamp, a literal
   `.`, then the exact raw body).
3. Compute `HMAC-SHA256(signed_payload, endpoint_secret)` → hex digest.
4. Compare the computed digest to the header's `v1` using a **constant-time comparison** (timing-attack
   safe — not plain `==`).
5. Reject if `|now - t|` exceeds your tolerance (replay-attack protection).

## Replay tolerance

- Official SDKs default to a **300-second (5-minute)** tolerance between the signed `t` and the current
  server time. Events older/newer than that are rejected as possible replays.
- Overridable as an extra `constructEvent`/`construct_event` parameter (name varies): stripe-ruby
  `tolerance:` kwarg (`DEFAULT_TOLERANCE = 300`); stripe-go `ConstructEventWithTolerance` /
  `DefaultTolerance = 300*time.Second`; stripe-elixir `construct_event(payload, sig, secret, tolerance \\ 300)`.
- **Never set tolerance to 0** — that disables the recency/replay check entirely.
- Keep server clocks reasonably in sync (NTP); large clock skew causes false rejections.

> Provenance note: the literal `300` constant is corroborated from stripe-ruby / stripe-go SDK source
> and a docs-search summary of `docs.stripe.com/webhooks/signature`; the fetched docs page itself did
> not render the number in extracted prose. Treat as high-confidence, SDK-sourced — not a verbatim
> docs quote.

## The raw-body trap (most common failure after wrong secret)

`requestBody` **must be the exact bytes Stripe sent.** Any middleware that runs a generic JSON
body-parser globally *before* your webhook route typically re-encodes/reorders the body, and
verification then fails even with the correct secret.

Fix (conceptual, universal across stacks): give the webhook route **raw-body access** — mount it before
the global parser, or exclude it from the parser, so the handler sees unmodified bytes. This is
documented explicitly for Express, Next.js, and AWS Lambda API Gateway, but the underlying cause —
raw-body integrity — applies to every framework.

## The error you will see

```
Webhook signature verification failed.
Err: No signatures found matching the expected signature for payload.
```

Ranked root causes:

1. **Wrong / mismatched endpoint secret** (most common) — CLI secret used against a Dashboard endpoint
   or vice-versa; wrong endpoint's secret; stale secret after rotation.
2. **Modified / re-serialized body** — a body-parser or framework transformed the payload.
3. **Middleware ordering** — the raw body wasn't preserved for this route.

Also check: correct `Stripe-Signature` header forwarded intact (proxies sometimes strip/rename
headers), and clock skew vs the tolerance window.

## Sources

- https://docs.stripe.com/webhooks/signature
- https://docs.stripe.com/webhooks
- https://github.com/stripe/stripe-ruby/blob/master/lib/stripe/webhook.rb (tolerance constant)
- https://github.com/stripe/stripe-go/blob/master/webhook/client.go (tolerance constant)
