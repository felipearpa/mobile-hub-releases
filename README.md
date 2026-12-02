# Mobile Hub

Mobile Hub mirrors a real iPhone or Android phone live in a window on your Mac, and
lets AI agents see and drive it through MCP: they take screenshots, read what is on
screen, tap, swipe, type, press buttons, and open apps and links. Nothing is
installed on the phone.

**Mobile Hub is in beta.** Expect rough edges, and expect updates.

This repository holds only the releases: the installer of each version and what it
changed. The source code is not public.

## What your Mac needs

- A Mac with Apple silicon, on macOS 27 or later.
- For iPhones: Xcode 27 or later, installed and selected (Xcode › Settings ›
  Locations), before you open Mobile Hub. Mobile Hub reads iPhones through Xcode's
  own tools. The iPhone must be on iOS 27, trust this Mac, and have Developer Mode
  on (Settings › Privacy & Security).
- For Android phones: Android's SDK Platform-Tools, with `adb` in
  `~/Library/Android/sdk/platform-tools` (where Android Studio puts it),
  `/opt/homebrew/bin` or `/usr/local/bin` (where Homebrew puts it). The phone must
  have USB debugging on and allow this Mac. Over Wi-Fi, an Android 11 or later
  phone on the same network as your Mac, with Wireless debugging on and paired with
  this Mac; Mobile Hub can pair it for you.

You need only the part for the phones you use: iPhones work without `adb`, and
Android phones without Xcode.

## Install

1. Open the [latest release](https://github.com/felipearpa/mobile-hub-releases/releases/latest)
   and download the `.dmg` under Assets.
2. Open the `.dmg` and drag Mobile Hub to the Applications folder.
3. Open Mobile Hub from Applications. macOS asks once whether to open an app
   downloaded from the internet: choose Open. The first time you mirror a phone over
   Wi-Fi, macOS also asks whether Mobile Hub may find devices on your local network:
   allow it.

Run Mobile Hub from Applications, not from the `.dmg`: it can't update itself from
there.

## Connect an agent

Mobile Hub's MCP server is a program inside the app. For Claude Code, run once:

```sh
claude mcp add --scope user mobile-hub -- "/Applications/Mobile Hub.app/Contents/MacOS/mobile-hub-mcp"
```

For another MCP client, give it that same program,
`/Applications/Mobile Hub.app/Contents/MacOS/mobile-hub-mcp`, as a command it starts
(standard input and output). It opens Mobile Hub when it isn't running.

## Updates

Mobile Hub checks this repository's latest release for a newer version when it
opens and once a day while it runs, so it contacts GitHub. When there is one, its
toolbar shows "Update to" and the version; a click updates and restarts it. While
phones are connected or agents are attached, it asks first and offers to update when
you quit. "Check for Updates…" in the app's menu checks now.

Besides that check and its download, Mobile Hub talks only to your phones, by cable
or over your local network.

## What changed

Each [release](https://github.com/felipearpa/mobile-hub-releases/releases) lists
what its version added, changed and fixed. The same notes show in the app before it
updates.

## Licences

Mobile Hub includes open-source software. Its licences are in
`THIRD_PARTY_NOTICES.md`, inside the app (right-click Mobile Hub, Show Package
Contents, then Contents › Resources).

<p align="center">
  <a href="https://github.com/felipearpa">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/felipearpa-horizontal-white.svg">
      <img src="assets/felipearpa-horizontal.svg" alt="felipearpa" width="160">
    </picture>
  </a>
</p>
