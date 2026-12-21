# Mobile Hub

Mirror real iPhones and Android phones live on your Mac, and let AI agents see and
drive them over MCP — take screenshots, read the screen, tap, swipe, type, and open
apps. Nothing is installed on the phone.

> **Beta:** Expect rough edges and frequent updates.

<p align="center">
  <img src="assets/demo.gif" alt="Claude Code driving a real iPhone in Mobile Hub" width="100%">
</p>

## Requirements

- Apple silicon Mac on macOS 26 or later.
- **iPhone:** Xcode 27+ (opened once) and Developer Mode on.
- **Android:** `adb` (Android SDK Platform-Tools) with USB or Wireless debugging on.

You only need the tools for the phones you use.

## Install

1. Download the `.dmg` from the [latest release](https://github.com/felipearpa/mobile-hub-releases/releases/latest).
2. Open the `.dmg` and drag **Mobile Hub** to **Applications**.
3. Open **Mobile Hub** from Applications and allow the first-launch and local network prompts.

## Connect an agent

For **Claude Code**, run once:

```sh
claude mcp add --scope user mobile-hub -- "/Applications/Mobile Hub.app/Contents/MacOS/mobile-hub-mcp"
```

For any other MCP client, add `/Applications/Mobile Hub.app/Contents/MacOS/mobile-hub-mcp`
as a stdio command. Mobile Hub checks GitHub releases for updates automatically.

<p align="center">
  <a href="https://github.com/felipearpa">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/felipearpa-horizontal-white.svg">
      <img src="assets/felipearpa-horizontal.svg" alt="felipearpa" width="160">
    </picture>
  </a>
</p>
