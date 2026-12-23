# Capito — downloads

Installers for the [Capito](https://trycapito.com) desktop app. This repo holds
releases and nothing else; the source lives in `desktop-capito`.

It is public for one reason: the app checks for its own updates, and it has to
be able to read this release feed without credentials. A private feed would
mean shipping a GitHub token inside every copy of Capito.

## Latest version

| Platform | Download |
|---|---|
| Windows | [Capito-Setup.exe](https://github.com/vitthalg17/capito-releases/releases/latest/download/Capito-Setup.exe) |
| macOS (Apple silicon) | [Capito-arm64.dmg](https://github.com/vitthalg17/capito-releases/releases/latest/download/Capito-arm64.dmg) |
| macOS (Intel) | [Capito-x64.dmg](https://github.com/vitthalg17/capito-releases/releases/latest/download/Capito-x64.dmg) |
| Linux | [Capito-x86_64.AppImage](https://github.com/vitthalg17/capito-releases/releases/latest/download/Capito-x86_64.AppImage) |

Those links are stable across versions — the artifacts are named without the
version number, so the download button on the site never needs updating.

## Updating

Capito updates itself. It checks a few times a day, downloads in the
background, and applies the update the next time you quit — a recording is
never interrupted, and it will not use your bandwidth while one is running.

The Mac app is signed and notarised by Apple, so it opens normally on macOS 12
or later. The Windows installer is not code-signed yet, so Windows shows a
SmartScreen warning on first install (More info → Run anyway).
