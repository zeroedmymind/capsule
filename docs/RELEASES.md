# Capsule Beta releases

## 2.5.0 beta 2

**Build 23 · Apple silicon · macOS 26 or later**

[Download](https://github.com/zeroedmymind/capsule/releases/download/v2.5.0-beta.2/Capsule-Beta-2.5.0-beta.2-macOS-arm64.zip) · [SHA-256 checksum](https://github.com/zeroedmymind/capsule/releases/download/v2.5.0-beta.2/SHA256SUMS.txt)

This update focuses on the icon and menu bar experience. The beta remains free, with Capsule Basic’s feature set.

### Changes

- **Ripple app icon:** a soft liquid surface inside the original rounded capsule.
- **Live menu bar meter:** the capsule responds smoothly to the microphone level.
- **Microphone status:** a red sealed capsule indicates mute; a yellow exclamation indicates an audio error. The menu bar icon keeps its shape as the meter moves.

Smart cleanup, Room Calibration, Capsule Mic routing and processed WAV recording remain included. Manual filters, Smart+ and Instrumental are still reserved for Capsule Studio.

### Installation notes

Quit any other Capsule edition before opening the beta. Your existing recordings and profiles remain available; Studio-only profiles will not activate a manual chain in the beta.

The app is ad-hoc signed, **not Developer ID signed or notarized**. macOS may warn about or block it. Follow [Apple’s guidance](https://support.apple.com/en-us/102445); do not disable security protections.

The optional experimental `CapsuleMic.pkg` is unsigned and not notarized, requires administrator approval and a restart, and never installs automatically. If Capsule Mic already works on your Mac, there is no need to reinstall it for this update. [Routing details](ROUTING.md).

Automated audio, edition access, recording, menu bar, installer and package checks passed. Clean-Mac installation and audio in receiving call apps have not been verified for this release. Back up important recordings and test locally before relying on the beta in a call.

## 2.5.0 beta 1

**Build 15 · Apple silicon · macOS 26 or later**

The first 2.5.0 beta introduced the Basic feature set, retaining unlimited Smart cleanup and processed WAV recording. The update also refined Room Calibration for quiet speech, remembered settings per microphone and kept existing saved Studio profiles and recordings accessible.

Capsule Free was renamed Capsule Basic. Capsule Studio’s planned one-time pricing is $19 introductory / $29 regular; purchases are not open.

[Beta 1 release](https://github.com/zeroedmymind/capsule/releases/tag/v2.5.0-beta.1) · [Original release notes](https://github.com/zeroedmymind/capsule/blob/v2.5.0-beta.1/docs/RELEASES.md)

## Earlier full-toolset betas

The public downloads for `v2.4.0-beta.1` and `v2.4.0-beta.2` were withdrawn. Release records were retained as drafts. Already downloaded copies are not remotely disabled; their original use permission remains unchanged.

[Guide](USER_GUIDE.md) · [Editions](EDITIONS.md) · [Beta license](BETA_LICENSE.md) · [Privacy](PRIVACY.md) · [Report an issue](https://github.com/zeroedmymind/capsule/issues)
