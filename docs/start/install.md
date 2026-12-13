---
title: "Install"
description: "Download and open the LastLooks desktop app on macOS or Windows, and find the lastlooks CLI and MCP server inside it."
url: https://lastlooks.ca/docs/start/install/
markdown_url: https://lastlooks.ca/docs/start/install.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Install

> Download and open the LastLooks desktop app on macOS or Windows, and find the lastlooks CLI and MCP server inside it.

Download the installer and open it. Mac builds are signed and notarized; Windows asks for a one-time approval. FFmpeg and FFprobe are bundled. The beta is free and needs no account; the current version is at the top of the [Changelog](/changelog/).

## Downloads

| Platform | File | Direct link |
|---|---|---|
| macOS, Apple Silicon (M1 and later) | `LastLooks_0.1.0_aarch64.dmg` | [Download](https://github.com/arulths/lastlooks/releases/latest/download/LastLooks_0.1.0_aarch64.dmg) |
| macOS, Intel | `LastLooks_0.1.0_x64.dmg` | [Download](https://github.com/arulths/lastlooks/releases/latest/download/LastLooks_0.1.0_x64.dmg) |
| Windows 10/11, 64-bit | `LastLooks_0.1.0_x64-setup.exe` | [Download](https://github.com/arulths/lastlooks/releases/latest/download/LastLooks_0.1.0_x64-setup.exe) |

## macOS

1. Open the `.dmg` and drag **LastLooks** into **Applications**.
2. Open it.

## Windows

1. Run `LastLooks_0.1.0_x64-setup.exe`.
2. On the SmartScreen prompt, click **More info**, then **Run anyway**.
3. Finish the installer and open LastLooks from the Start menu.

## The lastlooks CLI and MCP server

The CLI and MCP server are one binary, `lastlooks`, and it ships inside the app. There is nothing separate to download or build.

| Platform | Binary |
|---|---|
| macOS | `/Applications/LastLooks.app/Contents/MacOS/lastlooks` |
| Windows | `lastlooks.exe` in the LastLooks install folder |

The app's **Local AI** panel shows the exact path in a config you can copy into an AI assistant ([MCP server](/docs/ai/mcp-server/)). To use it in a terminal, call it by that path or add an alias, for example on macOS:

```bash
alias lastlooks="/Applications/LastLooks.app/Contents/MacOS/lastlooks"
lastlooks --version
```

Developers can also build it from the repository with `cargo build --release -p vqc-cli`.

It finds `ffmpeg` and `ffprobe` in this order:

1. `VQC_FFMPEG_PATH` and `VQC_FFPROBE_PATH` environment variables.
2. Next to the `lastlooks` executable, or in `.tools/bin` next to it.
3. `.tools/bin` in the current directory, its parent, or its grandparent.
4. System `PATH`.

If none is found, scans fail with `FFmpeg/FFprobe not found`.

## Uninstall

- macOS: drag `LastLooks.app` from Applications to the Trash.
- Windows: **Settings > Apps > Installed apps > LastLooks > Uninstall**.
