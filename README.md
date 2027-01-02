# AP Note Pad

[![views](https://hits.sh/github.com/atharvpawar16/AP-Note-Pad.svg?label=views)](https://hits.sh/github.com/atharvpawar16/AP-Note-Pad/)

A Windows 11 desktop sticky-notes app: frameless glass-style notes that live on the
desktop, with per-day text and task lists, tray control, and automatic JSON backups.

[![Tests](https://github.com/atharvpawar16/AP-Note-Pad/actions/workflows/tests.yml/badge.svg)](https://github.com/atharvpawar16/AP-Note-Pad/actions/workflows/tests.yml)

**Docs:** [User guide](docs/USER-GUIDE.md) · [Development notes](docs/DEVELOPMENT.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

## Screenshot

![AP Note Pad note window on Windows 11](docs/demo-screenshot.png)

A real note window on Windows 11. The task text in this screenshot was replaced
for privacy.

## Features

- Frameless notes, one window per note, Apple-style glass look (acrylic/mica/solid styles)
- Day-wise notes: date bar with Prev/Next; tomorrow's note opens only when that day starts
- Tick-box checklists per day; past days are never deleted
- Starts with Windows and restores each note's position and size
- Notes stay on the desktop (no taskbar button) and come back after Show Desktop (Win+D);
  this recovery can be toggled from the tray ("Bring notes back after Show Desktop")
- Tray menu: New note, Search, Theme, Opacity, Font size, Glass style, Trash,
  Start with Windows, Uninstall, Quit
- Shortcuts: Ctrl+Alt+N new note, Ctrl+Alt+F search
- Rotating JSON backups with quarantine-on-damage: a corrupted notes file is moved
  aside instead of overwriting older backups
- Per-user NSIS installer (no admin) with a proper uninstaller: you choose at
  uninstall time whether your notes and backups are kept or removed

## Data

Notes live in `%APPDATA%\AP Note Pad` (notes.json plus dated backups). Uninstalling
the app does not touch them unless you explicitly ask it to.

## Install

The Windows installer (`AP-Note-Pad-Setup-0.3.7.exe`) is on the
[Releases](https://github.com/atharvpawar16/AP-Note-Pad/releases) page. Before
installing, copy your `%APPDATA%\AP Note Pad` folder somewhere safe; a good habit
before any update. A portable zip (`AP-Note-Pad-Portable-0.3.7.zip`) is on the
same page: unzip it and run `AP Note Pad.exe`. Both use the same notes in
`%APPDATA%\AP Note Pad`. Running from source also works, as described below.

The installer sets up the app per-user under
`%LOCALAPPDATA%\Programs\AP Note Pad`; no administrator rights needed. The build is
unsigned, so Windows SmartScreen may show its standard warning for unrecognized apps.

### Check your download

Because the build is unsigned there is no certificate to vouch for it, so each
release publishes the SHA-256 of its files. Compare before you run anything:

```
9dc6a3941532457494ca99e552a200674ac0d0455435528812837ac56e258f1e  AP-Note-Pad-Setup-0.3.7.exe
6eb50488d4e3defd1983de94dca9e74f605ed71765445005d4de0a827d123222  AP-Note-Pad-Portable-0.3.7.zip
```

On Windows: `certutil -hashfile AP-Note-Pad-Setup-0.3.7.exe SHA256`. On Linux or
macOS: `sha256sum` or `shasum -a 256`. A different hash means the file did not
download intact, or did not come from this repository's release page.

## Build from source

Requires Node.js LTS.

```
npm install
npm start          # run from source
npm run dist       # portable folder in dist/ via electron-packager
```

Installer build (Linux or Windows with NSIS 3.x):

```
node scripts/gen-nsis.js        # regenerate uninstall manifests from dist/
makensis installer.nsi          # produces AP-Note-Pad-Setup-<version>.exe
```

## Tests

```
node tests/store.test.js        # store/quarantine/backup unit checks (plain node)
```

`src/selftest.js` is an in-app integration harness (needs an X display on
Linux; excluded from packaged builds).

## Release status

v0.3.7 is the current app version, published on
[Releases](https://github.com/atharvpawar16/AP-Note-Pad/releases). The installer
was built from this source tree at tag `v0.3.7`. It was verified on the author's
Windows 11 machine on 2026-11-24: installed over 0.3.6 and uninstalled choosing
to keep notes, both completing cleanly (author-reported).

0.3.7 ships the hardened uninstaller and fixes the known issue in the delivered
0.3.6 installer, whose uninstaller could stop early on some machines before
finishing. When that happened it deleted nothing, but it could leave the app
stopped and its "Start with Windows" entry removed.

## Verification status

Verified on the author's Windows 11 machine (author-reported): install, note
visibility and Win+D recovery (v0.3.6); install over 0.3.6 and uninstall keeping
notes (v0.3.7, 2026-11-24). The build and test harness otherwise runs on Linux.
Behavior on the Windows lock screen and virtual desktops is not verified.
