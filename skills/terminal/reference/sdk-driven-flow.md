# Terminal — SDK-driven flow (in depth)

Pinned API version `2026-06-24.dahlia`. SDK-driven means an **on-device app** (JavaScript, iOS, Android, or React Native Terminal SDK) discovers, connects to, and drives the reader directly — your backend only mints connection tokens and PaymentIntents. Contrast with the primary path in `server-driven-flow.md`, where the backend does all of that over REST and no SDK ships on the device.

## When to choose SDK-driven over server-driven

- **Bluetooth mobile readers (M2, WisePad 3, Chipper 2X BT) require it** — they have no server-driven path at all.
- You need a **custom checkout UI on the reader's own screen** (loyalty, upsell, order review) beyond the plain cart display server-driven offers.
- For smart readers (S700 / S710 / T600 / WisePOS E / Verifone) on the **JavaScript SDK specifically**, Stripe's own guidance leans the other way: the JS SDK needs the POS and the reader on the **same local network with working local DNS**, which is more fragile in complex network environments — Stripe recommends **server-driven** for those cases. iOS/Android/React Native SDKs don't have this constraint the same way.
- Decision shortcut: smart reader + backend-only logic → server-driven (fewer moving parts). Bluetooth reader, or reader-screen UI needed → SDK-driven.

## Platforms

Four SDKs cover the model: **JavaScript** (browser), **iOS**, **Android**, **React Native**. React Native apps use the dedicated Stripe Terminal React Native SDK, not the plain JS SDK. JS SDK browser support: Chrome, Safari, Firefox (desktop), Edge (Windows), and the Android native browser (4.4+).

## The shape: discover → connect → collect → confirm

All four SDKs follow the same four-step shape once initialized. Exact method names differ slightly by platform; the JS SDK names below are doc-verified — treat iOS/Android/React Native method names as **conceptually equivalent, confirm exact signatures against their own SDK references** before writing code.

### 0. Initialize the SDK and wire the connection-token callback
```javascript
const terminal = StripeTerminal.create({
  onFetchConnectionToken: fetchConnectionToken,   // required — see connection-tokens-and-locations.md
  onUnexpectedReaderDisconnect: unexpectedDisconnect, // required
  onConnectionStatusChange: (status) => {},       // optional
  onPaymentStatusChange: (status) => {},          // optional
});

async function fetchConnectionToken() {
  const res = await fetch('https://YOUR_BACKEND/connection_token', { method: 'POST' });
  const data = await res.json();
  return data.secret; // the ConnectionToken.secret your backend minted
}
```
The SDK calls `onFetchConnectionToken` itself whenever it needs a fresh token — your app never touches the connection-token secret's lifecycle directly.

### 1. Discover readers
```javascript
const discoverResult = await terminal.discoverReaders({ simulated: true }); // false for physical hardware
// discoverResult: { discoveredReaders: Reader[], error? }
```
Pass `simulated: true` in test mode to find the SDK's built-in simulated reader instead of physical hardware (see `testing-simulated-reader.md`). A `location` filter option is also accepted to scope discovery.

### 2. Connect to a reader
```javascript
const connectResult = await terminal.connectReader(discoveredReaders[0], {
  fail_if_in_use: false, // optional
});
// connectResult: { reader: Reader, error? }
```
Do not cache the returned `Reader` object across sessions — its underlying IP/connection state can change.

### 3. Collect the payment method
```javascript
const collectResult = await terminal.collectPaymentMethod(clientSecret, {
  config_override: {
    skip_tipping: false,
    tipping: { eligible_amount: 2500 },
    enable_customer_cancellation: true,
    moto: false, // mail/telephone order — no card physically present
  },
});
// collectResult: { paymentIntent, error? }
```
`clientSecret` is the PaymentIntent's client secret from your backend-created `card_present` PaymentIntent (same object model as server-driven — see `../SKILL.md` step 1). This is the customer-facing "dip/tap/swipe" moment; the reader's own screen drives the interaction.

### 4. Process (confirm) the payment
```javascript
const processResult = await terminal.processPayment(collectResult.paymentIntent, {
  config_override: { return_url: 'https://your-app/return' }, // for redirect-based methods
});
// processResult: { paymentIntent, error? }
```
`processPayment` is the current JS SDK name for what earlier SDK versions called `confirmPaymentIntent` — if you're reading older sample code, treat the two as the same step. It can be canceled mid-flight via `cancelProcessPayment()`; an in-flight `collectPaymentMethod` is canceled via `cancelCollectPaymentMethod()`.

### 5. Get the result and capture
Same result semantics as server-driven: `processResult.paymentIntent.status` moves through `requires_capture` (manual capture) → capture via `POST /v1/payment_intents/{id}/capture`, or `succeeded` directly on automatic capture. Fulfilment webhooks (`payment_intent.succeeded`, etc.) still apply — see **stripe-suite:webhooks**.

## Tap to Pay

Tap to Pay turns a **compatible phone itself into the reader** — no external hardware, no `discoverReaders`/`connectReader` against a physical device. It ships as part of the iOS, Android, and React Native Terminal SDKs (not JavaScript — there is no browser-based Tap to Pay). Device requirements: iPhone XS or later (iOS) or an NFC-capable Android device meeting Stripe's certified-device list. Tap to Pay is **out of scope depth here beyond this pointer** — confirm exact onboarding/entitlement steps (e.g. Apple's Tap to Pay on iPhone entitlement) against the platform SDK docs before implementing.

## Gotchas specific to SDK-driven

- **JS SDK + smart reader = same local network requirement.** POS device and reader must share a network with functioning local DNS resolution. If that's not guaranteed in your deployment (multi-site retail, flaky store WiFi), prefer server-driven.
- **`discoverReaders`/`connectReader` params are JS-SDK-verified here** — do not assume identical param names on iOS/Android/React Native without checking their SDK references.
- Connection tokens are **short-lived and single-use** — mint one per `onFetchConnectionToken` call, never reuse or pre-generate a pool.

## Sources
- https://docs.stripe.com/terminal/references/api/js-sdk
- https://docs.stripe.com/terminal/payments/connect-reader?terminal-sdk-platform=js&reader-type=simulated
- https://docs.stripe.com/terminal/payments/collect-card-payment?terminal-sdk-platform=js
- https://docs.stripe.com/terminal/payments/setup-integration?terminal-sdk-platform=js
- https://docs.stripe.com/terminal/designing-integration
