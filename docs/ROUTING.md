# Calls & routing

Capsule can process a microphone locally without a virtual audio device. Sending that sound to another app needs a compatible virtual microphone.

> Capsule is still in development. No public Capsule Mic installer is available from this repository yet. These notes describe the current workflow; release-specific installation instructions will accompany an approved download.

## The audio path

**Your microphone → Capsule → virtual microphone → your call app**

Your call app’s output stays on headphones or speakers. For the first listening test, use headphones to avoid feeding speaker audio back into the microphone.

1. In Capsule, select your **physical microphone** in the microphone menu.
2. Expand **Virtual mic & routing**. **Automatic** prefers Capsule Mic when its input and send devices are available; compatible BlackHole devices are fallbacks. **Off** keeps the sound local.
3. In the receiving app, select the input shown beside **Sending to** in Capsule. Selecting your physical microphone there would bypass Capsule’s filters.
4. Speak and check that the receiving app’s input meter moves. Muting Capsule should silence the processed feed.

These last two checks matter: an installed device or a moving meter inside Capsule does not establish that the receiving app is using it.

## Audio sent to other apps

The virtual microphone carries the **processed microphone**. Backing tracks, Replay, and headphone playback stay separate. A test loop stays private unless sharing is enabled.

An optional Raw recording captures the original mic, including when the processed microphone is muted. Keep that distinction in mind when recording.

Closing Capsule’s window leaves it available in the menu bar. Quitting Capsule ends the live feed. Changing the Mac’s default input is optional and is not required when you select the virtual mic directly in your call app.

## If the call sounds wrong

- Check the input device in both Capsule and the receiving app.
- Check Capsule’s mute state and the receiving app’s microphone permission.
- If the voice sounds overprocessed, check for extra noise reduction or automatic gain in the receiving app.
- If a virtual mic connection fails, Capsule’s **Retry** control restarts its audio engine.
- Try a local recording to separate microphone problems from call-app routing problems.

Capsule Mic’s current local development installer requires administrator approval and a Mac restart. It is not Developer ID signed or notarized. This repository does not recommend bypassing macOS security checks; wait for release-specific installation guidance.

[Back to Capsule](../README.md) · [User guide](USER_GUIDE.md)
