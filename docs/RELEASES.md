# Capsule Beta releases

## v2.4.0-beta.1

Early public prerelease. Free to download and test; not a stable release.

There is one public build, **Capsule Beta**, free to test with no payment or activation, no automatic expiry, and no donation or coffee controls. Application source remains private.

In-app version: **2.4.0 beta 1**. Bundle version: **13**. The release tag remains **v2.4.0-beta.1**.

### Downloads

[Capsule Beta v2.4.0-beta.1 release](https://github.com/zeroedmymind/capsule/releases/tag/v2.4.0-beta.1)

| Asset | Contents |
| --- | --- |
| [Capsule-Beta-2.4.0-beta.1-macOS-arm64.zip](https://github.com/zeroedmymind/capsule/releases/download/v2.4.0-beta.1/Capsule-Beta-2.4.0-beta.1-macOS-arm64.zip) | The sole app ZIP, containing Capsule Beta.app and its bundled optional Capsule Mic installer. |
| [SHA256SUMS.txt](https://github.com/zeroedmymind/capsule/releases/download/v2.4.0-beta.1/SHA256SUMS.txt) | SHA-256 checksum for the ZIP. |

CapsuleMic.pkg is bundled in the app, not a separate download asset.

### Requirements

- Apple silicon Mac (arm64); no Intel build.
- macOS 26 or later.
- Microphone permission for live audio.
- Administrator approval and a restart only if you choose to install the optional Capsule Mic driver.

### Included tools

Smart voice cleanup, Capsule Studio controls, eight reorderable filters, microphone profiles, A/B comparison, recording and WAV clip export, and Instrumental mode with a tuner, reverb, and backing tracks. See the [user guide](USER_GUIDE.md) for instructions.

### Check the download

Download the ZIP and SHA256SUMS.txt from the same versioned release. In the folder containing both files, run:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

If the ZIP is missing or the checksum fails, do not open it. Check the filenames and download both files again from the versioned release. A matching checksum only confirms that the ZIP matches the supplied checksum; it does not establish Developer ID trust, notarization, or safety.

### Installation and coexistence

Beta uses app identifier **com.capsuleaudio.app.beta** and separate Audio Unit subtype **CpBt**.

Follow [app installation](USER_GUIDE.md#install-the-beta-app). Keep **Capsule Beta.app** separate from existing apps; do not replace or remove Capsule Pro. Quit other Capsule editions before using Beta, and leave their login entries unchanged.

Presets in **~/Library/Application Support/Capsule/** and recordings in **~/Music/Capsule Recordings/** are shared with other Capsule editions. Back them up before testing. Beta is not an isolated copy of that data.

**Capsule Mic is experimental.** The bundled **CapsuleMic.pkg** is optional, unsigned, and not notarized. It never runs automatically. It installs **/Library/Audio/Plug-Ins/HAL/CapsuleMic.driver** system-wide, requires administrator approval and a restart, and can affect an existing Capsule Mic setup used by another edition. Read the [driver instructions and limitations](ROUTING.md#optional-capsule-mic-installation) before choosing to install it. Local processing and recording do not require its installation.

### Optional external features

**Search Lyrics**, including submitting the song field with Return, sends the song-title/artist query to LRCLIB. The field may start with a local filename; review it before sending. **Open in Spotify** opens Spotify externally. See [usage details](USER_GUIDE.md#lyrics-and-spotify) and [Privacy](PRIVACY.md).

### Checks and limitations

The app has **ad-hoc signatures, no Developer ID, and no notarization**. macOS warns about unverified software and may block it. Review [Apple’s official safe-open guidance](https://support.apple.com/en-us/102445) before deciding whether to trust this early unnotarized build. There is no guarantee that all Macs or managed Macs can open it or install the driver.

- **Automated checks:** the build, Rust DSP tests, Swift regression checks, native Settings rendering, complete notices and ZIP extraction checks passed. Payment/support controls are absent from the Beta executable.
- **Clean-Mac installation:** not tested; still pending.
- **Real call-app routing:** not tested; still pending. Driver detection or a local audio meter is not a substitute.
- **Default Gatekeeper assessment:** rejected, as expected for this ad-hoc build without Developer ID/notarization. Signature-integrity checks passed, but do not establish developer trust.

Do not disable macOS security protections to use this beta. Test locally before depending on it for a call or recording session.

### License and notices

[Beta license](BETA_LICENSE.md) · [Privacy](PRIVACY.md) · [Ownership notice](../OWNERSHIP.txt) · [Third-party licenses](THIRD_PARTY_LICENSES.txt)

## Report an issue

Use [Issues](https://github.com/zeroedmymind/capsule/issues) for reproducible problems or focused suggestions. Include the Capsule Beta version, Mac model/chip, macOS version, and steps to reproduce. For routing issues, include the microphone, selected route, receiving app and version, and whether you restarted after installing Capsule Mic. Remove personal information from screenshots and logs; do not post private recordings or credentials.

[Back to Capsule Beta](../README.md)
