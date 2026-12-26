# Capsule Beta guide

Capsule processes your microphone on your Mac. This beta includes Basic’s Smart cleanup and recording tools. It is free to test and does not ask for payment.

## Install the beta app

1. Download the DMG from the [current release](https://github.com/zeroedmymind/capsule/releases/tag/v2.5.0-beta.3). It requires Apple silicon and macOS 26 or later.
2. Compare its SHA-256 checksum with the release’s `SHA256SUMS.txt` if you want to check the download.
3. Quit other Capsule editions, open the disk image and drag **Capsule Beta.app** onto **Applications**. Eject the image after copying. A ZIP is also available if you prefer.
4. Open it and grant microphone access if you choose to use live audio.

This beta has an ad-hoc signature, no Developer ID and no notarization. macOS can warn about or block it. Only approve software you trust, following [Apple’s official instructions](https://support.apple.com/en-us/102445). Do not disable Gatekeeper or remove security protections. Managed Macs may prevent installation.

## Updates

Choose **Capsule Beta → Check for Updates…** to check manually. In Settings → Updates, you can turn on automatic checks and downloads. Both start off. Updates are signed and stay on the same edition; an ordinary beta update cannot turn into a Studio purchase.

Finish recordings or sound tests before updating. Your settings and recordings stay in place, and the mic driver is not reinstalled. These update signatures do not remove the first-install macOS warnings above. Older betas need one manual installation of beta 3 before this updater is available.

## Set up your microphone

Select the physical microphone in Capsule’s input menu. Use headphones for Listen to avoid speaker feedback. Speak at a normal volume and leave space below clipping for louder words.

Start with **Voice cleanup** near the middle. Raise it for steady background noise. Lower it if quiet words lose detail. **Profiles and tools → Room calibration** measures room noise and speech and adjusts Smart while keeping the same cleanup slider. Recalibrate after moving the microphone or changing input gain.

Smart remembers the current settings for each microphone. The beta has no Studio voice mode, Instrumental or manual filter editing. The Filters tab explains which manual controls belong to Studio; opening it does not turn off Smart.

## Use Capsule in calls

Keep the physical microphone selected in Capsule. Choose **Capsule Mic** as the input in the receiving app. **Automatic** uses Capsule Mic only when its input/send pair is available. **Off** keeps audio local. Capsule does not substitute another installed driver.

If Capsule Mic is missing, **Install Capsule Mic…** opens the optional bundled installer. It is experimental, unsigned and not notarized. Installing requires your approval, administrator authorization and a restart. It does not remove other audio drivers or change the default input by itself. [Full routing instructions](ROUTING.md).

Setting the Mac’s default microphone is a separate choice in routing settings. Confirm the receiving app’s meter responds. Quitting Capsule stops its processed feed; closing the window keeps it in the menu bar.

## Listen, Replay and mute

**Listen** monitors the processed microphone through your selected output. **Replay** repeats your last phrase during a pause. Use headphones and start at a low volume. Mute silences the processed feed, including new processed recordings.

The menu bar capsule fills with your microphone level. A sealed red capsule means muted, and a yellow exclamation indicates an audio error. Click the capsule to mute, listen, or change the input microphone, listening output and available profile.

The keyboard shortcuts are listed in Settings. Shift-drag makes slider adjustments finer. Double-click resets a supported control to its default.

## Recordings

Record starts a processed **24-bit / 48 kHz WAV**. Stop saves it in `Music/Capsule Recordings`. There is no recording time limit, but free storage and system resources still matter.

Use Recordings to listen, rename, search, mark favourites and export a copy in its original format. Studio adds new raw-track capture, M4A capture and clip trimming. Existing older recordings, including raw tracks, remain accessible and exportable.

## Other editions and shared folders

Do not run two Capsule editions simultaneously. The beta has its own preference and microphone-permission identity. Custom presets, app-profile files and recordings use shared local Capsule folders. Back up `~/Library/Application Support/Capsule` and `~/Music/Capsule Recordings` before testing.

Unavailable Studio profiles remain stored. Basic/Beta will not activate their manual chain. A stored Smart sound keeps its cleanup amount, valid room calibration and output trim. The beta does not delete your files or overwrite a named Studio preset merely because you open it.

Deleting the app does not delete recordings, shared settings or an installed mic driver. See [routing](ROUTING.md) before removing a driver used by other software.

## Feedback

[Report a bug](https://github.com/zeroedmymind/capsule/issues) with the version, macOS version, microphone and exact steps. Issues are public. Remove personal details from screenshots and logs; do not upload private recordings or payment information.

[Editions](EDITIONS.md) · [Privacy](PRIVACY.md) · [Beta license](BETA_LICENSE.md)
