<p align="center">
  <img src="assets/icon.svg" width="96" alt="Aelin icon">
</p>

<h1 align="center">Aelin</h1>

<p align="center">
  <b>Every device, anywhere, all at once.</b><br>
  See and control your iPhone, iPad, Android phone or another computer from your Mac, Windows PC or Linux computer.<br>
  Over a cable, over Wi‑Fi, or from the other side of the world.
</p>

<p align="center">
  <a href="https://github.com/aelinapp/aelin/releases/latest"><b>Download</b></a> ·
  <a href="https://aelin.app">Website</a> ·
  <a href="https://aelin.app/help/">Help</a> ·
  <a href="https://aelin.app/help/privacy">Privacy</a> ·
  <a href="https://github.com/aelinapp/aelin/issues/new/choose">Report a problem</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/app-home-dark.webp">
    <img src="assets/app-home-light.webp" width="820" alt="Aelin's All Devices window: this Mac, an iPhone being mirrored, an Android phone and an iPad">
  </picture>
</p>

## What it does

- **Mirror** a phone or tablet in a window shaped like the device: smooth (up to 120 fps), low delay, with sound.
- **Control** it with your mouse and keyboard: tap, swipe, type, paste, Home, Back, rotate, lock.
- **Unlock** it with its saved passcode, kept in your system keyring.
- **Record** the phone, or your computer's screen, to a video file.
- **Share** a phone or your screen with another computer: on your network, or over the internet with a one-time code. Connections are direct and encrypted end to end; a relay helps only when a network blocks the direct path.

No account and no tracking. [How it works](https://aelin.app/help/how/mirroring).

## Download

Aelin is in beta. Get the newest build from [Releases](https://github.com/aelinapp/aelin/releases/latest):

| Computer | File |
|---|---|
| Mac with Apple silicon, macOS 26.7 or newer | `Aelin-<version>.dmg` (signed and notarized by Apple) |
| Windows 11, 64-bit | `Aelin-<version>-x64.msi` (not signed yet: Windows warns once) |
| Ubuntu 26.04, GNOME on Wayland | `aelin_<version>_amd64.deb` |

Step-by-step install: [aelin.app/help/install](https://aelin.app/help/install). Phones, tablets and versions: [What Aelin runs on](https://aelin.app/help/supported).

## Report a problem

1. In Aelin, open **Settings › About**, click **Diagnose…**, then **Report a problem…**, and save the report. It is one `.zip` you can read first. Device names, IDs, host and user names and IP addresses are replaced; your screen, sound, clipboard and passcodes are never in it.
2. [Open an issue](https://github.com/aelinapp/aelin/issues/new/choose) and attach the `.zip`.

Search the [open issues](https://github.com/aelinapp/aelin/issues) first. If someone already reported it, add a 👍 and your report there.

Questions and ideas go to [Discussions](https://github.com/aelinapp/aelin/discussions).

## About this repository

This repository holds Aelin's releases, issues and discussions. Aelin's source code is not public. The server (`aelin-relay`, for [running your own](https://aelin.app/help/how/own-server)) will be published as open source after the beta.

Security problems: please don't open a public issue. See [SECURITY.md](SECURITY.md).
