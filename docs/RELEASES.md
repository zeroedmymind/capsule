# Capsule Beta releases

## 2.5.0 beta 1

**Build 15 · Apple silicon · macOS 26 or later**

[Download](https://github.com/zeroedmymind/capsule/releases/download/v2.5.0-beta.1/Capsule-Beta-2.5.0-beta.1-macOS-arm64.zip) · [SHA-256 checksum](https://github.com/zeroedmymind/capsule/releases/download/v2.5.0-beta.1/SHA256SUMS.txt)

Free to test, with no payments, donations, activation or automatic expiry. This release uses **Capsule Basic’s feature set**.

### Changes

- Smart cleanup stays unlimited, with Room Calibration, per-microphone settings and peak protection.
- Calibration retains the same cleanup slider and leaves more room below measured speech for quiet words.
- Processed 24-bit WAV recording, playback, search, favourites and ordinary export remain included.
- Studio and Instrumental modes, individual filter editing, per-app profiles, comparison, new raw capture, M4A and trimming are reserved for Studio.
- Clicking a locked tool opens an explanation. It never stops the microphone or starts a payment. This beta has no checkout.
- Previously saved Studio profiles are kept, but cannot activate a manual chain in Basic/Beta. Existing recordings, including raw tracks, remain readable and exportable.
- The guide and privacy notice now describe the tools actually included in this beta.
- Capsule Free is now named **Capsule Basic**. The paid edition is **Capsule Studio**, with $19 introductory / $29 regular one-time pricing. No subscription. Purchases are not open.

### Capsule Mic

Automatic routing selects Capsule Mic only when its input and send pair are available. Off keeps audio local. No other installed driver is automatically selected.

The optional experimental `CapsuleMic.pkg` is bundled inside the app. It is unsigned and not notarized, requires administrator approval and a restart, and never installs automatically. Changing the Mac’s default input is a separate choice. Existing working Capsule Mic installations do not need to be reinstalled for this app update. [Routing details](ROUTING.md).

### Checks and limitations

Automated build checks cover edition access and restored configurations, Basic/Beta recording restrictions, Smart calibration, upgrade state ordering, the DSP, controls, profiles and packaged notices. The app and Audio Unit passed ad-hoc signature-integrity checks. The release ZIP was extracted and checked against its packaged identity and notices.

The upgrade tests use a fixture service, not a real payment provider. No live payment, authenticated Studio delivery or automated purchase installation has been verified.

This build is **not Developer ID signed or notarized**. An intact ad-hoc signature is not proof of developer trust. macOS may block it. Read [Apple’s guidance](https://support.apple.com/en-us/102445); do not disable security protections.

Clean-Mac installation and audio in a receiving call app remain **unverified**. Synthetic checks are not a substitute for those tests. Back up important recordings and test locally before relying on the beta in a call.

### Earlier full-toolset betas

`v2.4.0-beta.1` and `v2.4.0-beta.2` have been withdrawn from public GitHub downloads. Their release records were retained as drafts, not destroyed. Copies already downloaded are not remotely disabled and retain their original use permission. Use the current download for new testing.

[Guide](USER_GUIDE.md) · [Editions](EDITIONS.md) · [Beta license](BETA_LICENSE.md) · [Privacy](PRIVACY.md) · [Report an issue](https://github.com/zeroedmymind/capsule/issues)
