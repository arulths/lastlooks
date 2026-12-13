---
title: "Introduction"
description: "What LastLooks is, what is shipped, and what data leaves your computer."
url: https://lastlooks.ca/docs/start/
markdown_url: https://lastlooks.ca/docs/start.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Introduction

> What LastLooks is, what is shipped, and what data leaves your computer.

LastLooks is an offline QC tool: it scans a finished `.mov`, `.mp4`, `.mxf` or `.mkv` export for technical mistakes and exports frame-accurate timeline markers for your editor. The engine makes no network calls.

## What it checks

- Black flash frames and black gaps (normal head/tail fades ignored).
- Frozen frames (the Slides / Screencast target ignores static slides).
- Integrated loudness and true peak against a delivery target.
- Dead stereo channel and phase inversion.
- Variable frame rate (VFR), audio sample-rate mismatch, missing or truncated audio.

Full list: [All checks](/docs/checks/).

## Two products

| | LastLooks | LastLooks AI |
|---|---|---|
| What it is | Desktop app with the `lastlooks` CLI and local MCP server (`lastlooks mcp`) inside it | Your own AI assistant connected to that MCP server: Claude, Cursor, VS Code, Codex CLI, Gemini CLI, LM Studio or any assistant that supports local MCP servers (not ChatGPT yet) |
| Status | Shipped (public beta) | Shipped (public beta) |
| Network | None | Your assistant calls the local server; frames it requests go to its model provider under your plan, or stay on your machine with a local model |
| Finds | Technical signal and spec problems, delivery checklists, version changes, end-card and logo matches | The same, plus judgement: spelling, wrong names or prices, missing disclaimers, placeholder graphics, wrong logo, script/voice-over mismatch |

## What is shipped

- **Desktop app** for macOS (Apple Silicon, Intel) and Windows, free: 11 checks and 5 delivery targets; Resolve marker EDL (tested by hand in Resolve 21.2 free); Premiere CSV (import not yet verified).
- **Inside the app**: the `lastlooks` CLI and the `lastlooks mcp` server with 12 tools and 5 workflows. Nothing extra to install.
- **New in 0.1.0-alpha.6**: [watch folders and batch scan](/docs/workflows/watch-folders/), [delivery checklists and client profiles](/docs/workflows/delivery-checklist/), [version compare and end-card/logo check](/docs/workflows/compare-versions/), and [LastLooks AI](/docs/ai/). These run from the CLI and through an AI assistant; app screens for them come in the next release.

Details: [Feature status](/docs/reference/status/). Release notes: [Changelog](/changelog/).

## Privacy model

- Files are read locally with a bundled FFmpeg; results are written locally. Nothing is uploaded.
- No account, no engine telemetry, no API key.
- The app never uploads. An AI assistant you connect to `lastlooks mcp` receives what the tools return (JSON, and small JPEG contact sheets when it asks for frames) and sends that to its model provider under your plan. With a local model (LM Studio) everything stays on your machine. LastLooks ships no LLM client, stores no API keys and bills no tokens.

## Next

[Install](/docs/start/install/) · [Quickstart: desktop app](/docs/start/quickstart-app/) · [Quickstart: CLI](/docs/start/quickstart-cli/) · [MCP server](/docs/ai/mcp-server/)
