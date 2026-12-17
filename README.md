# Ledge

The Dynamic Island, for the notch on Apple silicon Macs. Music and whatever
else is going on show up in the notch, and hovering it expands whatever it is
showing.

## What it does

- **Now playing** in the notch while a track plays: artwork on one side, a
  waveform on the other. Hover for the full player with seek, volume, shuffle,
  repeat, synced lyrics, and a waveform driven by real system audio.
- **Calls and recordings.** When an app uses the microphone, the notch shows
  which one and for how long. Camera use shows too, in the same orange and
  green as the system privacy dots.
- **Downloads and AirDrop** with a progress ring, and a short "Downloaded"
  when they finish. Hover for file sizes and Show in Finder. Safari, Finder
  copies and AirDrop report progress; Chrome does not, so its downloads are not
  shown.
- **Two at once.** The more important activity takes the notch and the other
  becomes a small circle beside it. Click the circle to swap them.
- **Alerts** for song changes, charging, low battery and Low Power Mode,
  AirPods and other Bluetooth devices connecting (with AirPods battery levels),
  Caps Lock, and finished downloads. They drop out of the notch as Liquid Glass
  pills, or appear inside the notch if you prefer.
- **Volume and brightness** in the notch instead of the middle of the screen,
  if you want it.

Every activity can be turned off separately in Settings → Live Activities.

## Installing

Download [Ledge.dmg](../../releases/latest/download/Ledge.dmg), open it and drag
Ledge into Applications. The universal build requires macOS 14.6 or later
and supports Apple silicon and Intel. Testing was on Apple silicon.

### If Apple can’t verify Ledge

Ledge hasn’t been notarized by Apple. Only continue if you trust the download
and are confident it hasn’t been modified.

1. Open **Ledge** from Applications, then dismiss the verification alert.
2. Go to **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** beside Ledge and confirm.

The button appears for about an hour after a blocked launch. If it’s missing,
try opening Ledge again. On managed Macs, contact your administrator.

**Stop if macOS says the app is damaged or will harm your Mac.**
See [Apple’s guide to these warnings](https://support.apple.com/en-us/102445).

## Permissions

Asked for only when a feature needs them: Accessibility for the media keys and
Caps Lock, audio capture for the live waveform, Automation for Spotify and
Music, Bluetooth for device alerts, and your Downloads folder for the cover art
inside local music files.

Microphone and camera activity needs no permission. Ledge reads whether an app
is recording, the same information that drives the system privacy dots.

## Updates

For version 2.2.2, quit Ledge and install the DMG manually. The updater
in 2.2.1 can reject a new build because its signature changes. If media
keys stop responding, check Ledge’s Accessibility permission.

## Source

[Browse the Ledge source code](https://github.com/crevxo/ledge-source).

## Credits

Ledge began from [Atoll](https://github.com/rutmehta/Atoll) by Rut Mehta,
MIT licensed. The original copyright and licence are kept in `LICENSE` here and
in the source. The media layer uses the MIT-licensed `mediaremote-adapter`.

## Bugs

Open an [issue](../../issues). This has mostly run on one Mac, so real reports
are useful — especially if the closed notch does not sit flush on yours, in
which case Settings → Appearance → Notch fit is the knob.
