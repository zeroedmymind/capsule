# Capsule Beta: calls & routing

Capsule Beta can process a microphone locally without a virtual audio device. Sending that sound to another app needs a compatible virtual microphone.

> These instructions describe the **v2.4.0-beta.1** prerelease. Clean-Mac installation and real call-app routing tests are still pending. An installed driver or a moving meter inside Capsule does not establish that a receiving app is using it.

Quit other Capsule editions before using Beta. Presets and recordings use [shared local folders](USER_GUIDE.md#other-editions-and-shared-folders); the driver described below is also shared system-wide.

## Optional Capsule Mic installation

**Capsule Mic is experimental.** Its **CapsuleMic.pkg** installer is bundled inside **Capsule Beta.app**, not offered as a separate release asset. The installer is **unsigned and not notarized**. It is never launched automatically, and the driver is never installed automatically. Local processing, recording, playback, and instrument practice do not require its installation.

The installer places the driver at:

```text
/Library/Audio/Plug-Ins/HAL/CapsuleMic.driver
```

This is a **system-wide audio plug-in**, not an isolated beta component. Installation or reinstallation can replace a driver used by Capsule Pro or another audio app. If you rely on an existing Capsule Mic setup, leave it unchanged while testing Beta.

Installation requires **administrator approval and a Mac restart**. macOS may warn about or block the unsigned package. Review [Apple’s official safe-open guidance](https://support.apple.com/en-us/102445) before deciding whether to trust it. Installation and use are not guaranteed on every Mac, including managed Macs. Do not disable macOS security protections to install it.

If you choose to install it:

1. Save open work and quit other Capsule editions and audio apps.
2. In Capsule Beta, open the microphone menu, expand **Virtual mic & routing**, and choose **Install Capsule Mic…**. This opens the bundled package in macOS Installer. Opening it is not administrator approval.
3. Quit Capsule Beta before proceeding. Review Installer’s system-wide installation and restart prompts. Approve only if you want this change and can authorize it as an administrator; otherwise cancel. You can continue using Beta locally with routing **Off**.
4. After installation, restart the Mac. An installation that finished without a restart may still need one. Save work before restarting.
5. Reopen only Capsule Beta and check whether Capsule Mic appears, then test the receiving app as described below. If the device remains unavailable, keep routing **Off** or use an existing compatible virtual mic and report the issue.

A completed installation or a detected device is not proof of clean-Mac compatibility or successful call-app routing. The app has ad-hoc signatures, no Developer ID and no notarization; its default Gatekeeper assessment is rejected.

## The audio path

**Your microphone → Capsule Beta → virtual microphone → your call app**

Your call app’s output stays on headphones or speakers. For the first listening test, use headphones to avoid feeding speaker audio back into the microphone.

1. In Capsule Beta, select your **physical microphone** in the microphone menu.
2. Expand **Virtual mic & routing**. **Automatic** prefers Capsule Mic when its input and send devices are available; compatible BlackHole devices are fallbacks. **Off** keeps the sound local. An explicit choice is remembered.
3. In the receiving app, select the input shown beside **Sending to** in Capsule Beta. Selecting your physical microphone there would bypass Capsule’s filters.
4. Speak and check that the receiving app’s input meter moves. Muting Capsule Beta should silence the processed feed. Test before relying on it in a call.

These are checks for your setup, not a claim that this beta has passed real call-app tests.

## Audio sent to other apps

The virtual microphone carries the **processed microphone**. Backing tracks, Replay, and headphone playback stay separate. A test loop stays private unless sharing is enabled.

An optional Raw recording captures the original mic, including when the processed microphone is muted. Keep that distinction in mind when recording.

Closing Capsule Beta’s window leaves it available in the menu bar. Quitting ends the live feed. Changing the Mac’s default input is optional and is not required when you select the virtual mic directly in your call app.

## If the call sounds wrong

- Check the input device in both Capsule Beta and the receiving app.
- Check Capsule’s mute state and the receiving app’s microphone permission.
- If the voice sounds overprocessed, check for extra noise reduction or automatic gain in the receiving app.
- If a virtual mic connection fails, Capsule’s **Retry** control restarts its audio engine.
- Try a local recording to separate microphone problems from call-app routing problems.

## Switch back or remove Capsule Mic

To switch back to an existing compatible BlackHole device, choose it explicitly in Capsule Beta and as the input in the receiving app. To stop using virtual routing, choose **Off** in Beta and your physical microphone in the receiving app. If you changed the Mac’s default input, restore it separately.

Removing Capsule Beta.app does not remove the system-wide driver. Leave Capsule Mic installed if Pro or another app still needs it. If you choose to remove it, switch routing off, quit Capsule and other audio apps, move only **/Library/Audio/Plug-Ins/HAL/CapsuleMic.driver** to the Trash with administrator approval, and restart the Mac. Do not remove other audio drivers or the shared preset and recording folders.

[Back to Capsule Beta](../README.md) · [User guide](USER_GUIDE.md) · [Release details](RELEASES.md)
