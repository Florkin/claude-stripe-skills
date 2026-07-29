# Terminal — Connection tokens, Locations, and reader registration

Pinned API version `2026-06-24.dahlia`. Cross-SDK: stripe-php `$stripe->terminal->connectionTokens->create(...)` · stripe-node `stripe.terminal.connectionTokens.create({...})` · stripe-python `stripe.terminal.ConnectionToken.create(...)`.

## ConnectionToken

A short-lived, single-use credential your **backend** mints so an **on-device SDK** can authenticate to Stripe and control a reader — without ever holding your secret key on the device. Only needed for the **SDK-driven** model (`sdk-driven-flow.md`); server-driven integrations skip this entirely.

```bash
curl https://api.stripe.com/v1/terminal/connection_tokens \
  -u sk_test_...:
```
Response:
```json
{
  "object": "terminal.connection_token",
  "secret": "pst_test_YWNjdF8..."
}
```

- **`location`** (optional param on create) — scopes the token to readers assigned to that `Location`. Omit it and the token works with any reader on the account. Location scoping applies only to internet-connected (smart) readers, not Bluetooth mobile readers.
- Your backend exposes this as its own endpoint (e.g. `POST /connection_token`) that the SDK calls via its `onFetchConnectionToken` callback — see `sdk-driven-flow.md` step 0. That endpoint must itself be authenticated/CSRF-protected: it's effectively a credential dispenser.
- Do not pre-generate or pool tokens — mint one per SDK request.

## Location

`Terminal.Location` (`tml_…`) represents a physical place — a store, a branch, a kiosk. It's the organizational unit that:
- groups readers registered to it,
- scopes `ConnectionToken`s (optionally),
- and enforces the **location country must match the account country** — Terminal only processes local currency for that pairing.

Required fields to create one: **`address`** (physical address) and **`display_name`** (human-readable label).

```bash
curl https://api.stripe.com/v1/terminal/locations \
  -u sk_test_...: \
  -d "display_name=My Store" \
  -d "address[line1]=123 Main St" \
  -d "address[city]=San Francisco" \
  -d "address[state]=CA" \
  -d "address[country]=US" \
  -d "address[postal_code]=94103"
```
Manageable via API or Dashboard. Exact optional-parameter surface beyond `address`/`display_name` (e.g. metadata) was not fully enumerated on the fetched pages — confirm on `docs.stripe.com/api/terminal/locations` before relying on anything past these two required fields.

## Registering a reader

Every reader — smart or mobile — must be **registered to your account** (and typically assigned to a `Location`) before it can process payments. The mechanism differs by reader class:

### Registration code (smart readers: S700 / S710 / T600 / WisePOS E / Verifone)
The reader generates a **registration code** on its own screen when first unboxed / factory-reset. You take that code and register it via API:

```bash
curl https://api.stripe.com/v1/terminal/readers \
  -u sk_test_...: \
  -d label="Blue Rabbit" \
  -d registration_code=<code-from-reader-screen> \
  -d location={{LOCATION_ID}}
```
- **`registration_code`** — required, from the reader's screen (or `simulated-wpe` / `simulated-s700` / `simulated-s710` for the simulated reader in test mode — see `testing-simulated-reader.md`).
- **`label`** — optional custom name; defaults to the registration code if omitted.
- **`location`** — the `Location` to assign the reader to.
- Response: a `Terminal.Reader` object (`tmr_…`).

### Discovery + connect (Bluetooth mobile readers: M2, WisePad 3, Chipper 2X BT)
These readers have **no server-driven path** — they're paired directly by the on-device SDK via Bluetooth `discoverReaders`/`connectReader` (see `sdk-driven-flow.md`), typically with a `locationId` passed at connect time rather than a separate registration-code API call.

## Reader lifecycle notes

- **`Terminal.Reader.status`** reports connectivity (`online` / `offline`).
- **S700 / S710 restart daily at midnight for PCI compliance** and disconnect from the POS app each morning — reconnect is required. Admin PIN default `0-7-1-3-9`.
- Smart readers can be de-registered/deleted via `DELETE /v1/terminal/readers/{id}` when decommissioned (confirm exact semantics on the API reference before scripting bulk teardown — UNVERIFIED depth here).
- **Firmware/config updates**: smart readers self-update; Bluetooth readers may require an update during `connectReader` (see the test-update simulation in `testing-simulated-reader.md`).

## Sources
- https://docs.stripe.com/api/terminal/connection_tokens/create
- https://docs.stripe.com/terminal/fleet/locations
- https://docs.stripe.com/terminal/fleet/register-readers
- https://docs.stripe.com/api/terminal/readers/create
- https://docs.stripe.com/api/terminal/readers
- https://docs.stripe.com/terminal/payments/setup-integration
