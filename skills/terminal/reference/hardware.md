# Stripe Terminal — Hardware lineup

Pinned API version `2026-06-24.dahlia`. All readers below are **verified real, current Stripe products**. Where a spec was not confirmed on a fetched official page it is marked **UNVERIFIED** — confirm on docs.stripe.com before relying on it. Never state an unconfirmed spec as fact.

## Reader tiers at a glance

- **Smart (internet-connected) readers** — run Android on-device, accept tap/chip/swipe, and are the **only tier that supports server-driven integration** (they also support all four SDKs). Support offline mode. Examples: S700, S710, T600, WisePOS E, Verifone family.
- **Mobile (Bluetooth) readers** — driven by a client SDK only (**no server-driven**, no JavaScript SDK). **Offline mode IS supported** on this tier (via the SDKs). Examples: M2, WisePad 3, Chipper 2X BT.
- **Tap to Pay** — the phone's own NFC is the reader; no external hardware. iOS / Android / React Native SDK only.

Server-driven exclusion of mobile/Bluetooth readers is explicit on docs.stripe.com/terminal/designing-integration.

> **Two orthogonal axes — do not conflate them.**
> *Server-driven vs SDK* is about **who drives the reader**; *offline* is about **connectivity tolerance**.
> Offline mode is an **SDK-only capability** (iOS / Android / React Native) and is **not supported with
> server-driven integrations**, on any reader tier — including smart readers that otherwise support
> offline. Conversely, Bluetooth readers **do** support offline, they just can't be server-driven.
> Sources: docs.stripe.com/terminal/designing-integration ("server-driven integration does not support
> mobile readers / offline payments"); docs.stripe.com/terminal/features/operate-offline/overview
> (offline reader tables for both `reader-type=internet` and `reader-type=bluetooth` list SDK
> integrations only).

## Smart readers

### Stripe Reader S710 — (one of the user's readers)
- **Connectivity:** WiFi, Ethernet (requires a dock or hub), Bluetooth for accessories, **and 4G/LTE cellular**. Cellular is listed verbatim under Connectivity on stripe.com/terminal/s710. **Network priority order is UNVERIFIED** — no fetched official page states an Ethernet → WiFi → cellular precedence; do not quote one.
- **Integration models:** server-driven **and** iOS / Android / React Native / JavaScript SDK-driven (all five confirmed on the S700/S710 docs page, which treats the two models as one product line).
- **Payment methods:** EMV chip, contactless, magstripe.
- **Offline:** Yes (SDK integrations only — see the axes note above; "Mode hors ligne" is listed on stripe.com/terminal/s710).
- **Tap to Pay:** No (Tap to Pay is a phone-as-reader product, not this hardware).
- **Notes:** The docs page documents S700 and S710 as a single product line and does **not** enumerate a difference between them; cellular appears only on the S710 marketing page. So "cellular is the differentiator" is a **reasonable inference, not a docs-stated fact** — the docs page never mentions cellular at all.
- Sources: https://docs.stripe.com/terminal/readers/stripe-reader-s700-s710 (integration models, daily restart, admin PIN) · https://stripe.com/terminal/s710 (4G/LTE, offline)

### Stripe Reader S700
- **Connectivity:** WiFi or Ethernet (via optional Stripe S700/S710 Hub). **No cellular** — that is the S710's differentiator.
- **Integration models:** server-driven + iOS / Android / React Native / JavaScript SDK. Standalone mode supported.
- **Payment methods:** EMV chip, contactless, magstripe.
- **Offline:** Yes.
- **Tap to Pay:** No.
- Source: https://docs.stripe.com/terminal/readers/stripe-reader-s700-s710

### Stripe Reader T600 — (one of the user's readers; NEW, announced Stripe Sessions 2026 / April 2026)
- **Connectivity:** WiFi, Ethernet (requires optional hub), Bluetooth **for accessories only** (not for connecting to a POS host).
- **Integration models:** server-driven + iOS / Android / React Native / JavaScript SDK. Because the T600 was not yet on the docs.stripe.com/terminal/smart-readers integration-matrix page at fetch time, treat the integration list as **consistent-with-family** (same support as S700/S710/WisePOS E) rather than line-by-line docs-verified.
- **Payment methods:** EMV chip, contactless, magstripe.
- **Offline:** **UNVERIFIED** — not explicitly listed in the offline-supported reader table at fetch time; likely yes given the Android smart-reader class, but confirm on docs.stripe.com before relying on it.
- **Tap to Pay:** No.
- **Hardware specs (from stripe.com/terminal/t600):** Android 15 countertop; 8.0in IPS LCD (1280×800, 500 nits, Dragontrail glass); Qualcomm SM6125; 4GB RAM / 64GB storage; **no battery, USB-C powered only**.
- **Pricing / availability / rollout regions:** **UNVERIFIED** — "contact sales" only on the fetched page; do not quote a price.
- **Docs page:** a dedicated docs.stripe.com/terminal/readers/stripe-reader-t600 page 404'd at check time; specs were sourced from the stripe.com/terminal/t600 marketing page.
- Source: https://stripe.com/terminal/t600

### BBPOS WisePOS E
- **Connectivity:** WiFi or Ethernet (via optional station).
- **Integration models:** server-driven + iOS / Android / React Native / JavaScript SDK (server-driven support explicitly confirmed on docs.stripe.com/terminal/smart-readers). Standalone **not** listed.
- **Payment methods:** EMV chip, contactless, magstripe.
- **Offline:** Yes.
- Source: https://docs.stripe.com/terminal/smart-readers

### Verifone family — V660p, UX700, P630, M425
- **Connectivity:** WiFi or Ethernet (some via station/adapter).
- **Integration models:** SDK-driven (iOS / Android / React Native / JavaScript). Server-driven is the smart-reader-family default but was **not independently confirmed per-model** on each device's own page — verify. **V660p** additionally supports **standalone** mode.
- **Payment methods:** EMV chip, contactless, magstripe.
- **Offline:** Yes (implied for internet smart readers; cross-check per model).
- **Notes:** V660p — portable with built-in printer. UX700 — weather-resistant, self-service/unattended. P630 — countertop, screen + numeric keypad. M425 — touchscreen + numeric keypad.
- Source: https://docs.stripe.com/terminal/readers/product-sheets

## Mobile (Bluetooth) readers — SDK-driven only

### Stripe Reader M2
- **Connectivity:** Bluetooth, or USB (Android SDK only for USB). **US only.**
- **Integration models:** iOS / Android / React Native SDK. **No server-driven, no JavaScript SDK.**
- **Payment methods:** EMV chip, contactless, magstripe.
- **Offline:** **Yes** — listed in the offline-supported reader table (`operate-offline/overview?reader-type=bluetooth`).
- Sources: https://docs.stripe.com/terminal/designing-integration · https://docs.stripe.com/terminal/features/operate-offline/overview

### BBPOS WisePad 3
- **Connectivity:** Bluetooth 4.2 BLE, or USB (Android SDK only for USB).
- **Integration models:** iOS / Android / React Native SDK. **No server-driven.**
- **Payment methods:** EMV chip, contactless (one docs table shows no magstripe).
- **Offline:** **Yes** — listed in the offline-supported reader table (`operate-offline/overview?reader-type=bluetooth`).
- Sources: https://docs.stripe.com/terminal/designing-integration · https://docs.stripe.com/terminal/features/operate-offline/overview

### BBPOS Chipper 2X BT
- **Connectivity:** Bluetooth.
- **Integration models:** SDK-driven (mobile-reader family).
- **Notes:** Listed on the official product-sheets index; its individual PDF spec sheet was not fetched, so connectivity/integration is **inferred from the mobile-reader family pattern**, not independently confirmed.
- **Offline:** **Yes** — named explicitly in the offline-supported reader table (`operate-offline/overview?reader-type=bluetooth`).
- Sources: https://docs.stripe.com/terminal/readers/product-sheets · https://docs.stripe.com/terminal/features/operate-offline/overview

## Tap to Pay — no external hardware

### Tap to Pay on iPhone
- **Reader:** the iPhone's built-in NFC.
- **Integration models:** iOS / React Native SDK only.
- **Payment methods:** contactless/NFC wallets + QR-based methods; Visa / Mastercard / Amex / Discover. **No EMV chip, no magstripe** (no physical card slot).
- **Device requirement:** iPhone **XS or later**, iOS version roughly one year old or newer.
- **Offline:** No.
- Source: https://stripe.com/terminal/devices, https://docs.stripe.com/terminal/payments/setup-reader/tap-to-pay

### Tap to Pay on Android
- **Reader:** the Android device's built-in NFC.
- **Integration models:** Android / React Native SDK only.
- **Payment methods:** contactless/NFC wallets (Apple Pay / Google Pay / Samsung Pay); Visa / Mastercard / Amex.
- **Device requirement:** no fixed hard requirement list found; Samsung Galaxy S22 / Galaxy A12 recommended for development.
- **Offline:** No.
- Source: https://stripe.com/terminal/devices, https://docs.stripe.com/terminal/tap-to-pay-readers

## Smart-reader operational gotchas (S700 / S710)
- Restart **daily at midnight** (PCI compliance) and **disconnect from the POS app each morning** — you must reconnect.
- Admin PIN default: `0-7-1-3-9`.
- Charging: 12W recommended; slow-charge mode below critical battery (~30 min to a safe level); stops charging outside 0–60°C.
- Source: https://docs.stripe.com/terminal/readers/stripe-reader-s700-s710

## UNVERIFIED — confirm before quoting as fact
- S700/S710 exact display size/touch specs (a commonly cited 5.5in figure is from third-party reseller pages, not docs.stripe.com / stripe.com/terminal/s700).
- **S710 network priority order** (Ethernet → WiFi → cellular) — not stated on any fetched official page.
- **"Cellular is the only S700↔S710 differentiator"** — an inference; the docs page documents them as one product line and never mentions cellular.
- Per-model server-driven support for the Verifone V660p / UX700 / P630 / M425 and the Chipper 2X BT (inferred from family pattern, not each device's own page).
- T600 offline-mode support; T600 pricing / availability / rollout regions; existence of a dedicated docs.stripe.com T600 technical page (404'd at check time). Note the T600 marketing page lists Ethernet/WiFi/Bluetooth-accessories but — unlike the S710 page — does **not** list "Mode hors ligne", so do not assume offline support.
- The **30-day "reader was online at this Location recently"** offline precondition (see `features-tipping-offline-receipts.md`) — could not be re-confirmed; the `operate-offline` pages fetched are variant indexes that did not render the requirement.

## Sources
- https://docs.stripe.com/terminal
- https://docs.stripe.com/terminal/designing-integration
- https://docs.stripe.com/terminal/smart-readers
- https://docs.stripe.com/terminal/mobile-readers
- https://docs.stripe.com/terminal/readers/product-sheets
- https://docs.stripe.com/terminal/readers/stripe-reader-s700-s710
- https://stripe.com/terminal/t600
- https://stripe.com/terminal/devices
- https://docs.stripe.com/terminal/payments/setup-reader/tap-to-pay
- https://docs.stripe.com/terminal/tap-to-pay-readers
- https://docs.stripe.com/terminal/features/operate-offline/overview (offline reader tables — `?reader-type=internet` and `?reader-type=bluetooth`)
- https://stripe.com/terminal/s710 (4G/LTE cellular, offline mode)
