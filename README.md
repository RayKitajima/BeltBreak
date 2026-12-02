# BeltBreak

**A Mac menu bar app that tells you when you have been sitting too long, and resets by itself when you walk away.**

This repository distributes the app and is the place to report problems. Downloads are on the
[Releases](https://github.com/RayKitajima/BeltBreak/releases/latest) page. The user guide is at
[craftclay.com/beltbreak](https://www.craftclay.com/beltbreak/).

Most break reminders run on a clock: they interrupt you on schedule whether or not you already got up, and
you have to tell them when you took a break. BeltBreak watches whether you are actually at your desk.
Your Mac listens for the Bluetooth signal of the Apple Watch you're wearing and combines its strength with
keyboard and mouse activity. While you sit, the timer runs. When you walk away for a couple of minutes, that
counts as a break and the timer goes back to zero. There is nothing to press.

- **One-time setup.** Register your Apple Watch once. After that the app needs no input.
- **Nothing to install on the Watch or iPhone.** The Mac only receives the Watch's Bluetooth advertisements.
  It does not pair with or connect to the Watch.
- **A reminder when it matters.** A notification after 30 minutes of sitting (5 to 120), repeated every 5 minutes
  while you stay seated. A break is 2 minutes away from the desk (1 to 15).
- **Quiet when you are not there.** After three reminders with no keyboard or mouse activity, it stops notifying
  until you touch the Mac again. Sleep, a locked screen and time outside your working hours are not counted.
- **At a glance.** The menu bar icon is a small pie that fills as you sit, with the minutes left until the next break.

The interface is in English and Japanese.

## Requirements

- macOS 27.0 or later
- A Mac with Apple silicon
- An Apple Watch, carried on you while you work. Wear the Watch on your wrist as usual; clipped to a belt works too,
  which is where the name comes from.
  Without a registered Watch the app still works, from keyboard and mouse activity alone.

## Installation

1. Download `BeltBreak-<version>.dmg` from the [latest release](https://github.com/RayKitajima/BeltBreak/releases/latest).
2. Open the disk image and drag `BeltBreak` onto the `Applications` shortcut next to it.
3. Open BeltBreak from `Applications`. It appears in the menu bar; there is no Dock icon.
4. Click the menu bar icon, choose **Find Watch**, and pick your Apple Watch from the list.
   macOS asks for permission to send notifications and to use Bluetooth.

The app is signed with a Developer ID and notarized by Apple. There is no automatic update: to update,
download the new disk image and replace the app.

To check a download, compare it with the `.sha256` file attached to the same release:

```bash
shasum -a 256 -c BeltBreak-<version>.dmg.sha256
```

## What it can and cannot tell

BeltBreak measures signal strength, not distance or posture. It learns what the signal looks like while you
type, and compares against that. It also counts you as seated while the Watch is received as densely as it
is at the desk, so the timer keeps running while you sit near the Mac without using it (reading, for example).

- If you leave the Watch on the desk and walk away, the app notices that the signal has stopped moving and
  treats it as being away, about an hour after your last input. Until then it counts the time as seated, and
  stops reminding after three reminders without input. If you often take the Watch off, set “When you’re
  not using the Mac” to “Stop counting” in Settings: the hour becomes five minutes, and in exchange the
  timer can also stop after five minutes while you sit still without using the Mac.
- While you stay close to the Mac (the next desk, the same room), the timer can keep running although you
  left your seat.
- Sitting very still without touching the Mac for more than an hour can pause the timer, and in some cases
  count as being away.
- A break is recognized about two minutes after your last input at the earliest.
- Bluetooth advertisements do not identify their owner. Check that the Watch you register is yours.

## Privacy

No accounts, cloud sync, ads, or telemetry. The app does not communicate with external servers and does not
check for updates. It reads the signal strength of the Watch's Bluetooth advertisements and the time since the
last keyboard or mouse input; it does not read what you type, and it reads no data from the Watch. Settings stay
on your Mac. The optional detailed log (off by default) is written only to
`~/Library/Application Support/BeltBreak/Sessions/`.

## Reporting a problem

Open an [issue](https://github.com/RayKitajima/BeltBreak/issues) and include the app version (shown under About at
the bottom of BeltBreak's Settings), your macOS version, your Apple Watch model, and the steps that lead to the problem.
Do not attach screenshots or logs that show private information.

Copyright © 2026 Ray Kitajima.
