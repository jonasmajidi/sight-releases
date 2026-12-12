# Sight releases

Downloads of [Sight](https://sight.photos), a photo editor for the Mac with a film emulator built in.

This repository only holds the downloads: the disk images are under [Releases](../../releases). Sight's source isn't here.

## What you need

- A Mac with Apple silicon (M1 or later)
- macOS 14 Sonoma or later
- A Sight account. Sight asks you to sign in the first time it opens; beta accounts are free.

## Install

1. Download `Sight.dmg` from the [latest release](../../releases/latest), open it and drag Sight onto the Applications folder.
2. The beta isn't notarised by Apple yet, so macOS stops it the first time. Click Done, then open System Settings › Privacy & Security and click Open Anyway. On macOS 14 you can instead Control-click Sight and choose Open.
3. Sign in. Your browser opens your Sight account; after that Sight works offline too.

From build 31, Sight updates itself: it looks once a day, or choose Sight › Check for Updates. From build 30 or earlier, drag the new Sight to Applications once and replace the old one. Your library, edits and looks stay as they were.

Each release also holds `Sight-<version>-<build>.zip` and `feed.json`, which Sight's updater uses; to install by hand, use `Sight.dmg`.

Each release lists the disk image's SHA-256, so you can check a download with `shasum -a 256 ~/Downloads/Sight.dmg`.

## Open-source parts

Sight includes open-source components, among them LibRaw (CDDL 1.0), which opens raws macOS can't read, and Lensfun's lens database (CC BY-SA 3.0). Their licences, notices and LibRaw's source come inside the app, in `Sight.app/Contents/Resources`.
