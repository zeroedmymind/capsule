# Capsule Beta: calls & routing

Capsule Beta uses **Capsule Mic** to send processed microphone audio to calls and games. Local processing, recording, playback and instrument practice do not require the driver.

> For **v2.4.0-beta.2**, displayed as **2.4.0 beta 2** (build **14**). Clean-Mac installation and real call-app tests remain unverified; see [release verification status](RELEASES.md#checks-and-limitations).

Quit other Capsule editions before using Beta. Presets and recordings use [shared local folders](USER_GUIDE.md#other-editions-and-shared-folders); Capsule Mic is also shared system-wide.

## The audio path

**Your physical microphone → Capsule Beta → Capsule Mic → your call app**

1. In Capsule Beta, select your **physical microphone** in the microphone menu.
2. Expand **Virtual mic & routing**. **Automatic** routes only to Capsule Mic when the **Capsule Mic** input and **Capsule Send** device are both available. If either is unavailable, Automatic does not select another device. **Off** keeps audio local. Your routing choice is remembered.
3. If Capsule Mic is missing, choose **Install Capsule Mic…** in the app and follow the [optional installation steps](#optional-capsule-mic-installation). Installation requires your consent; it is not automatic.
4. In the receiving app, select **Capsule Mic** as the input. Selecting your physical microphone there bypasses Capsule’s filters. Leave the call output on headphones or speakers; use headphones for your first listening test to avoid feedback.
5. Speak and check the receiving app’s input meter, then mute Capsule Beta and check that the processed feed is silent. Test before relying on it in a call.

Changing the Mac’s default input is optional and requires a separate, explicit user action. Neither opening Capsule Beta nor installing Capsule Mic changes that default. Keep the physical microphone selected as Capsule’s input.

## Optional Capsule Mic installation

**Capsule Mic is experimental.** Its **CapsuleMic.pkg** installer is bundled inside **Capsule Beta.app**, not offered as a separate release asset. The installer is **unsigned and not notarized**. It never runs automatically.

The installer places the system-wide audio plug-in at:

```text
/Library/Audio/Plug-Ins/HAL/CapsuleMic.driver
```

Installing or reinstalling it can replace an earlier Capsule Mic version used by Capsule Pro or another app. If you rely on that setup, leave it unchanged while testing Beta. **Other installed audio drivers are not removed or altered.**

Installation requires **administrator approval and a Mac restart**. macOS may warn about or block the unsigned package. Review [Apple’s official safe-open guidance](https://support.apple.com/en-us/102445) before deciding whether to trust it. Do not disable macOS security protections. Managed Macs may restrict installation.

If you choose to install it:

1. Save open work and quit other Capsule editions and audio apps.
2. In Capsule Beta, open the microphone menu, expand **Virtual mic & routing**, and choose **Install Capsule Mic…**. This opens the bundled package in macOS Installer; opening it is not administrator approval.
3. Quit Capsule Beta before proceeding. Review Installer’s system-wide installation and restart prompts. Approve only if you want this change and can authorize it as an administrator; otherwise cancel and continue locally with routing **Off**.
4. After installation, restart the Mac. An installation that finished without a restart may still need one.
5. Reopen only Capsule Beta and check for **Sending to Capsule Mic**. Capsule Send is hidden from ordinary device lists. If the route remains unavailable after restart, keep routing **Off** and report the issue. When it is available, check the receiving app using the steps above.

## Audio sent to other apps

Capsule Mic carries the **processed microphone**. Backing tracks, Replay and headphone playback stay separate. A test loop stays private unless sharing is enabled.

An optional Raw recording captures the original mic, including when the processed microphone is muted. Keep that distinction in mind when recording.

Closing Capsule Beta’s window leaves it available in the menu bar. Quitting ends the live feed.

## If the call sounds wrong

- Check the physical input in Capsule Beta and **Capsule Mic** in the receiving app.
- Check Capsule’s mute state and the receiving app’s microphone permission.
- If the voice sounds overprocessed, check for extra noise reduction or automatic gain in the receiving app.
- If the Capsule Mic connection fails, Capsule’s **Retry** control restarts its audio engine; it does not install the driver.
- Try a local recording to separate microphone problems from call-app routing problems.

## Stop routing or remove Capsule Mic

To stop virtual routing, choose **Off** in Beta and your physical microphone in the receiving app. If you changed the Mac’s default input, restore it separately.

Removing Capsule Beta.app does not remove the system-wide driver. Leave Capsule Mic installed if Pro or another app still needs it. If you choose to remove it, switch routing off, quit Capsule and other audio apps, move only **/Library/Audio/Plug-Ins/HAL/CapsuleMic.driver** to the Trash with administrator approval, and restart the Mac. Do not remove other audio drivers or the shared preset and recording folders.

[Back to Capsule Beta](../README.md) · [User guide](USER_GUIDE.md) · [Release details](RELEASES.md)
