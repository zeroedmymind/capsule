# Capsule user guide

> This guide describes the current development build. A public installer is not available yet; see [release status](RELEASES.md).

Capsule processes live microphone audio on Apple silicon Macs. It supports 24-bit audio at 48 kHz.

## Quick start

**Help → Capsule Guide** opens a brief **Welcome to Capsule** introduction, followed by five setup steps. Choose **Get started** to begin or **Skip guide** to explore on your own. The same guide appears on first launch; completing or skipping it prevents it from reopening automatically. The guide adapts to calls, voice recording or playing an instrument. Closing the guide returns to the previous tab.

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

**Edit → Undo** (⌘Z) and **Redo** (⇧⌘Z) cover sound changes, including profile selection and mode resets. A slider drag counts as one change. Each side of a comparison has its own history. Finishing a comparison keeps the chosen sound as one change. History clears when switching microphones or quitting Capsule.

## Audio diagnostics

The loudness meter opens **Audio levels**. A warning appears when the signal clips. In voice modes, Capsule also checks for low speech levels and persistent background noise. A sustained tone while Listen is on can indicate feedback. This warning is an estimate. The checks offer suggestions and leave the settings unchanged.

## Window size

**Window → Compact Size** shrinks Capsule to its minimum of 560 × 560 points. **Window → Restore Window Size** returns to the previous size. **Window → Reset Window Size** restores the default size on the current display.

In a narrow window, **Instrumental** puts Backing Track below the tuner. **Filters** groups the filters into two rows. Once a recording is saved, the sidebar button in **Recordings** opens the list and search. A/B controls move below the tabs when space is tight. The controls under the mode switch scroll independently, keeping **Listen**, **Replay** and **Record** in reach.

## Custom tuning

**Voice → Instrumental → Tuner** measures pitch before filters. The mic stays live. Choose **Custom** in the tuning menu. The arrow beside each string opens a grid of notes, with one row per octave. Capsule saves the six target notes automatically.

Selecting a note on the string bar locks the tuner to that string. **Auto** follows the nearest target. The needle moves left for a flat note and right for a sharp note. The reference pitch defaults to A at 440 Hz.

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

## Open Capsule at login

**Settings → General → Open Capsule at login** registers the running app with macOS for the current account. The switch checks the current macOS status each time Settings opens and when Capsule becomes active. If macOS needs approval, **Login Items…** opens the relevant System Settings pane. An older entry named Capsule can block a new registration. If the switch turns off and **Open at Login** already lists Capsule, remove only that entry using the minus button. Then turn on the switch in the current copy of Capsule. A single Capsule entry should appear in **Open at Login**.

Opening Capsule at login and granting microphone access are separate choices. Live audio starts once macOS grants microphone access.

## Calls and games

1. In Capsule, open the microphone menu and select the physical microphone.
2. Expand **Virtual mic & routing**. **Automatic** prefers **Capsule Mic** when both of its devices are available. Compatible BlackHole devices are fallbacks. **Off** keeps audio local. An explicit choice is remembered.
3. Capsule Mic installation is optional and requires administrator approval and a restart. No public installer is available yet. Follow the installation instructions attached to an approved release when one is published; see [Calls & routing](ROUTING.md).
4. In the calling app, choose the input named next to **Sending to**. Leave the output on headphones or speakers. Capsule can stay in the menu bar. Quitting ends the feed. The Mac’s default input remains unchanged unless explicitly set.
5. A moving input meter in the calling app confirms it receives audio. Capsule’s mute should silence that meter. If the sound is overprocessed, check whether the call app applies extra gain or noise reduction.

Recording, playback and instrument practice work without any virtual mic. An optional Raw track captures the original mic, even when the filtered mic is muted. The virtual mic carries the filtered mic only. Backing tracks, Replay and headphone playback stay separate. A test loop is private unless sharing is enabled.

To switch back, choose BlackHole explicitly in Capsule and as the input in the call app. For removal, switch off Capsule Mic, quit audio apps, move only **/Library/Audio/Plug-Ins/HAL/CapsuleMic.driver** to the Trash with administrator approval and restart the Mac.

## Features

- Eight reorderable filters cover rumble, gating, noise removal, EQ, sharp consonants, compression, warmth and limiting.
- **Listen** monitors the live mic. **Replay** plays back a short phrase. **Loop Raw Clip** previews the same phrase with different filters.
- Recordings go to **~/Music/Capsule Recordings/**. Practice sessions can also include a backing track and mix.
- Shortcuts work in the background. ⌃⌥M toggles mute, ⌃⌥C mutes while held, ⌃⌥L monitors the mic, ⌃⌥P cycles profiles and ⌃⌥B previews the original mic while held.

## About and support

Settings identifies your edition (**Capsule Free** or **Capsule Pro**) with the credit **© 2026 renneverie.** Ownership and complete third-party license texts are available there offline. The macOS app menu also includes About.

Capsule Free may show a coffee link in Settings when the creator has configured one. It opens only when you choose it; there are no launch popups or timed reminders. Capsule Pro has no donation controls. There is no in-app purchasing or activation in this development build.

[Back to Capsule](../README.md) · [Calls & routing](ROUTING.md)
