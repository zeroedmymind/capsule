<img src="docs/assets/capsule-icon.png" width="72" alt="Capsule app icon">

# Capsule Beta

A macOS app for microphone processing, recording, and instrument practice.

**Free to test. No payments, donations or activation.**

[Download for Apple silicon](https://github.com/zeroedmymind/capsule/releases/download/v2.4.0-beta.2/Capsule-Beta-2.4.0-beta.2-macOS-arm64.zip) · [Release notes](https://github.com/zeroedmymind/capsule/releases/tag/v2.4.0-beta.2) · [User guide](docs/USER_GUIDE.md) · [Report a bug](https://github.com/zeroedmymind/capsule/issues)

**2.4.0 beta 2 · build 14 · Apple silicon · macOS 26 or later**

## Before installing

This beta is **not Developer ID signed or notarized**. Ad-hoc signatures do not establish developer trust, and macOS may warn about or block it. Review [Apple’s safe-open guidance](https://support.apple.com/en-us/102445) before deciding whether to trust it. Do not disable macOS security protections; managed Macs may not allow it.

Clean-Mac installation and real call-app tests remain unverified for beta 2. Back up important recordings and [shared Capsule folders](docs/USER_GUIDE.md#other-editions-and-shared-folders), and quit other Capsule editions before testing.

[Installation](docs/USER_GUIDE.md#install-the-beta-app) · [Checksum](https://github.com/zeroedmymind/capsule/releases/download/v2.4.0-beta.2/SHA256SUMS.txt) · [Beta license](docs/BETA_LICENSE.md) · [Privacy](docs/PRIVACY.md)

## Features

- **Smart.** Noise reduction and gentle leveling in one control. Capsule Studio has separate noise, echo, tone, and volume controls.
- **Filters and profiles.** Reorder eight filters, save microphone profiles, and compare two sounds with level-matched listening.
- **Calls and games.** Send the processed mic through Capsule Mic. **Automatic** uses it only when its mic/send pair is available; **Off** keeps audio local. [Routing details](docs/ROUTING.md).
- **Recording.** Record processed and original tracks, review waveforms, trim a clip, and export a separate WAV.
- **Instrumental.** Dry input, a tuner, reverb, and backing-track practice. Optional lyrics search contacts LRCLIB; Spotify links open externally.

If Capsule Mic is missing, choose **Install Capsule Mic…** in the app. The bundled experimental installer is optional, unsigned and not notarized; it requires your approval in Installer, administrator authorization and a restart. It never runs automatically or removes or alters other audio drivers. Setting the Mac’s default input is a separate, explicit choice, not an installer effect. Local processing, recording and instrument practice work without it.

## About this repository

This is Capsule’s public home for documentation, downloads and feedback. Application source is maintained privately.

Capsule is my first personal product.

---

© 2026 **renneverie.** [Ownership](OWNERSHIP.txt) · [Third-party licenses](docs/THIRD_PARTY_LICENSES.txt)
