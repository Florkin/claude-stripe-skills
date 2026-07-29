# claude-stripe-skills

Six Claude Code skills for integrating Stripe. Code-forward (raw REST + cross-SDK notes), SDK-neutral,
framework-neutral, pinned to Stripe API version `2026-06-24.dahlia`.

Not affiliated with or endorsed by Stripe. See [Provenance & license](#provenance--license).

## Install

```
/plugin marketplace add Florkin/claude-stripe-skills
/plugin install stripe-suite@claude-stripe-skills
```

Skills are then invoked namespaced: `stripe-suite:payments`, `stripe-suite:billing`,
`stripe-suite:webhooks`, `stripe-suite:connect`, `stripe-suite:terminal`. Start from
`stripe-suite:integration` — it's the router: it classifies what you're building and hands off to the
right sibling skill and integration surface.

## The 6 skills

| Skill | Covers | Reach for it when |
|---|---|---|
| `stripe-suite:integration` | Router: classifies the ask, picks the integration surface (Payment Links / Checkout / Elements / mobile SDKs), shared foundations (auth, idempotency, money, errors, CLI, testing) | Any Stripe task, before writing code |
| `stripe-suite:payments` | One-time payments: PaymentIntents, Payment Links, Checkout Sessions, Payment Element, capture (automatic vs manual), SCA/3D Secure, refunds vs cancel | Accepting a single, on-demand payment for your own business |
| `stripe-suite:billing` | Subscriptions, plans/tiers, trials, proration, cancellation, automated invoicing, usage-based/metered billing (Billing Meters), dunning/Smart Retries, Customer Portal, subscription tax basics | Recurring revenue |
| `stripe-suite:connect` | Connected-account models (controller properties vs legacy standard/express/custom vs Accounts v2), the three charge topologies (direct/destination/separate charges and transfers), application fees, onboarding, KYC, payouts | Platforms/marketplaces paying out third parties |
| `stripe-suite:terminal` | Card-present payments: server-driven vs SDK-driven vs Tap to Pay, connection tokens, reader hardware, tipping, offline mode | In-person / point-of-sale |
| `stripe-suite:webhooks` | Building a webhook endpoint, `Stripe-Signature` verification, event delivery/retries/duplicates, which events matter per flow | Reacting to Stripe events server-side (used by every other skill above for fulfilment) |

## Honest positioning vs Stripe's own first-party skills

Stripe maintains its own skill bundle: `stripe@claude-plugins-official` (installable via
`claude plugin install`), or `npx skills add https://docs.stripe.com`. This suite is a
**complementary layer, not a substitute** for it.

The two take different approaches:

- **Stripe's `stripe-best-practices`** is prose "which API / what to avoid" decision guidance —
  near-zero runnable code, organized as `references/{payments,connect,billing,security,tax,treasury}.md`.
  It's Stripe-maintained and kept current with the API as it evolves.
- **This suite** is code-forward how-to — raw REST plus a cross-SDK one-liner for every example —
  and version-pinned rather than always-current. It goes deeper on two areas the official bundle
  doesn't cover well: **Terminal** (the official bundle has no Terminal skill at all) and
  **Webhooks** (the official bundle's coverage of signature verification is shallow).

Two things this suite deliberately does **not** cover — go to the official bundle instead:

- **Stripe Tax** — Stripe's own `tax.md` is the deep resource; this suite only touches subscription
  tax basics in passing.
- **API-version upgrades** — Stripe's `upgrade-stripe` skill handles migrating between API versions;
  this suite just pins one version and stops.

Stripe also ships `stripe-directory` and `stripe-projects`, which are unrelated products
(agentic-commerce discovery, infra provisioning) rather than integration guidance — not a comparison
point either way.

One practical warning: Stripe's `stripe-best-practices` triggers on essentially every "Stripe" ask,
which overlaps with this suite's own router (`stripe-suite:integration`). If you install both, expect
trigger competition and plan for dedup — this isn't sorted out for you.

If reading this makes the official, Stripe-maintained bundle sound like the better fit for what you
need, installing that instead is a reasonable outcome.

## The UNVERIFIED convention

This suite was written by fetching real docs.stripe.com pages. Claims confirmed on a fetched page are
asserted as fact. Claims that could not be confirmed against a live source are still written — because
omitting them would just push the gap onto the reader — but stamped **UNVERIFIED** with the exact URL
to check before relying on them.

There are **34 UNVERIFIED markers across 16 files** in this suite. They are not evenly spread; the
densest files are:

- `skills/terminal/reference/hardware.md` — 5
- Seven files at 3 each: `skills/connect/reference/accounts-and-onboarding.md`,
  `skills/connect/reference/charge-types.md`, `skills/billing/reference/usage-based.md`,
  `skills/terminal/reference/features-tipping-offline-receipts.md`, `skills/terminal/SKILL.md`,
  `skills/webhooks/reference/event-types-map.md`, `skills/integration/reference/glossary.md`
- Eight files at 1 each

That clustering is itself informative: Terminal hardware specifics, Connect account/charge-type
mechanics, and event-type mappings are where Stripe's docs are the hardest to pin down from a single
fetch, or where the answer is genuinely account/region/hardware-dependent.

One file has already been through a re-verification pass against live docs:
`skills/connect/reference/payouts-and-fees.md` went from 7 markers to 1, and that pass also **caught
a substantive error** — the file had implied that either value of `fees.payer`
(`application` *or* `stripe`) qualifies a platform for the Platform Pricing Tool. Only `application`
does; `stripe` (Accounts v2) is equivalent to `account` (v1) and means the connected account pays
Stripe's fees instead — the opposite condition. That is the kind of thing these markers exist to
flag, and the kind of correction re-verification is supposed to produce.

A marker is not an admission of sloppiness — it's a precise map of which lines to double-check before
shipping code that moves money. Deleting a marker doesn't verify anything; it just silently converts
"unconfirmed" into "asserted fact" for the next reader. That's why they stay, verbatim, until someone
actually re-checks the cited URL.

## Provenance & license

Extracted from a private, generalist Claude Code workflow setup and republished as a standalone
plugin. Community-maintained. **Not affiliated with, endorsed by, or reviewed by Stripe** — the name
and content are about Stripe, but this is an independent, unofficial repo.

MIT licensed — see [`LICENSE`](./LICENSE).
