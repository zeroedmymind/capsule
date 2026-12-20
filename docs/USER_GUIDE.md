# Capsule Beta user guide

> This guide is for **v2.4.0-beta.2**, displayed as **2.4.0 beta 2** (build **14**). See [release details and verification status](RELEASES.md).

Capsule Beta processes live microphone audio on Apple silicon Macs running macOS 26 or later. It supports 24-bit audio at 48 kHz.

## Install the beta app

Download **Capsule-Beta-2.4.0-beta.2-macOS-arm64.zip** and **SHA256SUMS.txt** from the [v2.4.0-beta.2 prerelease](https://github.com/zeroedmymind/capsule/releases/tag/v2.4.0-beta.2). See [download verification](RELEASES.md#check-the-download). Extract the ZIP, move **Capsule Beta.app** to Applications, and keep it separate from any existing Capsule app. Do not replace Capsule Pro or an older Capsule.app.

The app uses **ad-hoc signatures**. It has **no Developer ID and no notarization**. macOS warns about unverified software and may block it. Read [Apple’s official safe-open guidance](https://support.apple.com/en-us/102445) before choosing whether to trust this early beta. It is not guaranteed to run on every Mac; managed Macs may restrict it. Do not disable macOS security protections to use it.

Opening the app does not install Capsule Mic. You can use local processing, recording, playback, and instrument practice without installing a virtual microphone.

## Other editions and shared folders

**Quit all other Capsule editions, including Capsule Pro, before opening Beta.** Beta does not have isolated preset and recording folders:

- Presets: **~/Library/Application Support/Capsule/**, including **custom_presets.json**.
- Recordings: **~/Music/Capsule Recordings/**.

Back up both folders before testing. Changing saved presets or renaming or deleting recordings in Beta can affect what other editions see. Keep existing app bundles and login entries unchanged. Do not delete these shared folders when removing Beta.

The optional **experimental Capsule Mic** driver is also shared system-wide. Installing, reinstalling, or removing it can affect other Capsule editions and audio apps. Leave an existing driver in place if you rely on it for Pro; see [routing limitations](ROUTING.md#optional-capsule-mic-installation).

## Quick start

**Help → Capsule Guide** opens a brief **Welcome to Capsule** introduction, followed by five setup steps. Choose **Get started** to begin or **Not now** to explore on your own. The same guide appears on first launch; completing or skipping it prevents it from reopening automatically. The guide adapts to calls, voice recording or playing an instrument. Closing the guide returns to the previous tab.

**More → Room Calibration** is optional. It measures five seconds of room noise and ten seconds of speech. Applying the result creates a profile. The guide also offers this tool at the level check.

The gear at the top right opens **Settings** over the current tab. **⌘,** opens the same panel. **Done**, Escape or a click outside the panel closes it.

Hover hints explain what each control changes. EQ hints follow the frequency of each band.

The top selector and the mode switch support dragging and arrow keys. Dragging previews the choice until release. Sliders ease toward the marked default. Holding Shift allows fine adjustments even near the mark. A double-click restores the default.

- **Voice** starts in **Smart** on first launch. The Voice cleanup slider reduces background noise and gently evens out speech. Lower settings preserve more room sound. **Capsule Studio** has separate controls for noise reduction, room echo, tone and volume. **Instrumental** starts dry. Space adds reverb, and the mic stays live while tuning or playing a backing track.
- **Filters** remembers which extra controls are open for each filter. **Denoise → Auto notch** reduces a steady hum or whistle when Low-Cut is on.
- **Recordings** includes search, favorites, renaming and playback. When a recording stops, its live waveform stays visible until the saved track is ready. The waveform then shows the selected track. In Trim, two handles mark the start and end of the clip. Export Clip saves a separate 24-bit WAV and keeps the original.
- The microphone menu contains input, gain and voicing. Expand **Virtual mic & routing** for the call input, default mic and format controls. **More** contains profiles, comparison, calibration and a shortcut to the same guide.

**Listen**, **Replay** and **Record** stay in the same place in all three modes. The wave follows the filtered microphone and flattens when muted. With Reduce Motion enabled in macOS, the wave responds to sound without drifting across the screen. The LUFS meter shows loudness after filtering. A dash appears during silence or when the mic is inactive. The meter opens **Audio levels** for details.

## Microphone profiles and undo

Each microphone remembers its last mode and separate settings for Smart, Capsule Studio and Instrumental. Switching modes brings back the previous adjustments for that microphone. These settings include filter order, EQ, voicing and bypasses. They exclude hardware gain, output routing and temporary previews.

The microphone menu’s **Mic profile** control loads a saved sound. **Reset** returns the current mode to its defaults on this microphone. Editing a profile’s sound leaves the saved preset intact. An automatic app profile switch alone leaves the last manual settings intact.

**Edit → Undo** (⌘Z) and **Redo** (⇧⌘Z) cover sound changes, including profile selection and mode resets. A slider drag counts as one change. Each side of a comparison has its own history. Finishing a comparison keeps the chosen sound as one change. History clears when switching microphones or quitting Capsule Beta.

## Audio diagnostics

The loudness meter opens **Audio levels**. A warning appears when the signal clips. In voice modes, Capsule also checks for low speech levels and persistent background noise. A sustained tone while Listen is on can indicate feedback. This warning is an estimate. The checks offer suggestions and leave the settings unchanged.

## Window size

**Window → Compact Size** shrinks Capsule to its minimum of 560 × 560 points. **Window → Restore Window Size** returns to the previous size. **Window → Reset Window Size** restores the default size on the current display.

In a narrow window, **Instrumental** puts Backing Track below the tuner. **Filters** groups the filters into two rows. Once a recording is saved, the sidebar button in **Recordings** opens the list and search. A/B controls move below the tabs when space is tight. The controls under the mode switch scroll independently, keeping **Listen**, **Replay** and **Record** in reach.

## Custom tuning

**Voice → Instrumental → Tuner** measures pitch before filters. The mic stays live. Choose **Custom** in the tuning menu. The arrow beside each string opens a grid of notes, with one row per octave. Capsule saves the six target notes automatically.

Selecting a note on the string bar locks the tuner to that string. **Auto** follows the nearest target. The needle moves left for a flat note and right for a sharp note. The reference pitch defaults to A at 440 Hz.

## Lyrics and Spotify

In **Instrumental → Backing Track**, choosing **Search Lyrics** or pressing Return in the song field submits the song-title/artist query to **LRCLIB**. The field may start with a local track filename. Review or replace it before submitting; skip the search if you do not want to send it. **Import Lyrics…** lets you use a local LRC or text file instead.

**Open in Spotify** opens Spotify externally using the song field’s text or link. Spotify plays outside Capsule Beta and is not recorded as a backing track. Only local audio can be recorded as a backing track. These external features are optional; see [Privacy](PRIVACY.md).

## Compare two sounds

**More → Compare A/B** adds A and B to the top bar. A starts with the current settings. B starts with the original microphone signal. Each side has its own settings. For a comparison of two profiles, select B and choose a profile from the menu beside the switch. For a comparison of a single adjustment, choose **Copy A to B** and adjust one control on B.

The selected side is live, including for calls and recordings. Closing comparison keeps that sound and discards the other. Automatic profile switching pauses during comparison.

**Match listening levels** is on by default in the menu next to A/B. After enough sound on both sides, Capsule lowers the louder side in **Listen** or a test loop by up to 12 dB. This makes differences in tone easier to hear. The adjustment leaves call and recording levels unchanged.

For a private check, hold **⌃⌥B** (Control–Option–B) during **Listen** or a test loop to hear the unfiltered mic. Releasing the keys restores the processed sound. This shortcut leaves the live sound for calls and recordings unchanged. Mute cancels the preview.

**More → Noise Filter Test** compares three noise filters using the same five-second recording. The original recording is available for reference.

## App profiles

**More → Profiles** includes Smart, Capsule Studio, Instrumental, Late-Night Whisper and any saved profiles.

**Settings → App Profiles → Add App…** links an app to a profile. Search by app name or choose **Browse…**. Running apps appear first. The first assignment offers **Add & Enable** to turn on automatic switching. When a linked app becomes active, Capsule loads its profile. Removing the link keeps the saved profile.

New installations start with an empty list. An update removes unchanged example rules and keeps customized rules. Existing assignments to the retired noise and podcast profiles now use Smart and Capsule Studio, respectively.

## Open at login

**Settings → General → Open Capsule Beta at login** registers the running app with macOS for the current account. The switch checks the current macOS status each time Settings opens and when Capsule becomes active. If macOS needs approval, **Login Items…** opens the relevant System Settings pane.

Capsule Beta has a separate app identifier. For beta testing, prefer opening it manually and leave an existing Pro login entry unchanged. If another Capsule edition opens at login, quit it before opening Beta. Report registration problems rather than changing another edition’s setup.

Opening Capsule at login and granting microphone access are separate choices. Live audio starts once macOS grants microphone access.

## Calls and games

1. In Capsule Beta, open the microphone menu and select your **physical microphone**.
2. Expand **Virtual mic & routing**. **Automatic** routes only to **Capsule Mic** when the Capsule Mic input and Capsule Send device are both available. If either is unavailable, Automatic does not select another device. **Off** keeps audio local. Your routing choice is remembered.
3. If Capsule Mic is missing, choose **Install Capsule Mic…** in the app. The bundled experimental installer is optional, unsigned and not notarized, and never runs automatically. Read the [installation details](ROUTING.md#optional-capsule-mic-installation) before approving macOS Installer as an administrator and restarting the Mac. You can cancel and keep routing Off. Other installed audio drivers are not removed or altered.
4. In the calling app, choose **Capsule Mic** as the input and leave the output on headphones or speakers. Capsule Beta can stay in the menu bar; quitting ends the feed. The installer does not change the Mac’s default input. Setting that default is a separate, explicit user action and is not required for selecting Capsule Mic in a call app.
5. During your own test, check the calling app’s input meter while speaking and while muting Capsule Beta. The processed feed should be silent when muted. If the sound is overprocessed, check whether the call app applies extra gain or noise reduction.

Recording, playback and instrument practice work without Capsule Mic. An optional Raw track captures the original mic, even when the filtered mic is muted. The virtual mic carries the filtered mic only. Backing tracks, Replay and headphone playback stay separate. A test loop is private unless sharing is enabled.

To stop routing, choose **Off** in Capsule Beta and your physical microphone in the call app. See [driver removal](ROUTING.md#stop-routing-or-remove-capsule-mic) before removing Capsule Mic, especially if another edition uses it. Clean-Mac installation and real call-app tests remain unverified for beta 2.

## Features

- Eight reorderable filters cover rumble, gating, noise removal, EQ, sharp consonants, compression, warmth and limiting.
- **Listen** monitors the live mic. **Replay** plays back a short phrase. **Loop Raw Clip** previews the same phrase with different filters.
- Recordings go to **~/Music/Capsule Recordings/**. Practice sessions can also include a backing track and mix.
- Shortcuts work in the background. ⌃⌥M toggles mute, ⌃⌥C mutes while held, ⌃⌥L monitors the mic, ⌃⌥P cycles profiles and ⌃⌥B previews the original mic while held.

## About and feedback

Settings identifies the build as **Capsule Beta**, with the credit **© 2026 renneverie.** Ownership and complete third-party license texts are available there offline. The macOS app menu also includes About.

Capsule Beta is free to test, with no payment or activation, no automatic expiry, and no donation or coffee controls. Use [Issues](https://github.com/zeroedmymind/capsule/issues) to report a problem, with the beta version, Mac model, macOS version, and steps to reproduce.

[Beta license](BETA_LICENSE.md) · [Privacy](PRIVACY.md) · [Third-party licenses](THIRD_PARTY_LICENSES.txt)

[Back to Capsule Beta](../README.md) · [Calls & routing](ROUTING.md)
