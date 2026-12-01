# WeckPilot

[Deutsch](README.md) | **English**

WeckPilot is a modern, native alarm clock for macOS. It manages several alarm
times, weekly schedules and a gently rising volume in one compact window.

## Features

- any number of one-time or repeating alarms
- individual weekdays and labels
- snooze and a progressively rising volume
- settings stored locally
- German and English interface, following the system language or your own choice
- optional wake helper that can wake the Mac for an alarm
- native macOS app, signed and notarized by Apple

## Download

The current signed version is available as a DMG under
[Releases](https://github.com/nojan01/WeckPilot/releases/latest).

You need a Mac with Apple silicon. The optional wake helper needs administrator
rights and the Xcode Command Line Tools, because the included Swift source is
compiled locally and installed as a LaunchDaemon.

## Development

You need Node.js, Rust and the Tauri prerequisites for macOS.

```bash
npm ci
npm run tauri:dev
```

To create a release build:

```bash
npm run tauri:build
```

The complete signed and notarized release process uses the Developer ID stored
in the macOS keychain and the notarization profile `DesktopProfileManager`:

```bash
./release-macos.sh
```

The web interface is in `dist/`, the native Tauri code in `src-tauri/`.

## Theme interface

Desktop themes such as [Winter Theme](https://github.com/nojan01/Winter_Theme_macOS)
can show the next alarm and show or hide WeckPilot. The interface exists since
version 1.1.11. All themes use the same WeckPilot app; a separate variant per
theme is not needed.

**Detecting it.** `Info.plist` contains `WeckPilotThemeControl` with the version
of the interface (currently `1`). The bundle identifier is
`com.alarmmaster.clock`.

**Starting without a Dock icon.** A theme starts WeckPilot with the argument
`--desklet`. If the user opens the app later, the Dock icon appears as usual.

**Controlling it.** WeckPilot listens on the Unix socket
`weckpilot-control.sock` in the user's temporary directory (`$TMPDIR`). Each
connection sends exactly one byte:

| Byte | Effect |
| --- | --- |
| `s` | Show the window |
| `t` | Show the window or, if it is visible, hide it |
| `r` | Show the window and the Dock icon |

Other bytes are discarded.

**One instance.** Only one WeckPilot runs at a time. A second start passes its
request to the running instance and quits: as `s` with `--desklet`, otherwise
as `r`.

**Next alarm.** If the wake helper is set up, the next alarm is in
`/Users/Shared/WeckPilot/schedule.json`: `enabled`, `nextWake`
(`yyyy-MM-dd'T'HH:mm:ss`, local time), `alarmTime` and `label`.

Winter Theme 0.38 used the names `--winter-desklet`, `winter-weckpilot.sock`
and `WinterThemeDeskletLaunch`. They remain valid.

## Privacy

Alarms and settings are stored locally on the device. The interface loads the
Orbitron font from Google Fonts at runtime, which can open a connection to
Google servers.

## License

Copyright © 2026 Norbert Jander

WeckPilot is released under the [MIT License](LICENSE). Notices for the
open-source components it uses are in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The internal bundle ID stays unchanged so that updates remain compatible with
installed versions. WeckPilot keeps using existing alarms and an existing wake
helper.
