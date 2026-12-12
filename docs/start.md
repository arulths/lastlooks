---
title: "Introduction"
description: "What LastLooks is, what is shipped versus Preview, and what data leaves your computer."
url: https://lastlooks.ca/docs/start/
markdown_url: https://lastlooks.ca/docs/start.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Introduction

> What LastLooks is, what is shipped versus Preview, and what data leaves your computer.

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
| What it is | Desktop app, `lastlooks` CLI and local MCP server (`lastlooks mcp`) | Plugins for Claude (first), ChatGPT, Gemini and other assistants over the same `lastlooks mcp` server |
| Status | Shipped (public beta) | Preview |
| Network | None | Your AI app calls the local server; returned frames go to that provider under your plan |
| Finds | Technical signal and spec problems | The same, plus judgement: spelling, wrong names or prices, missing disclaimers, placeholder graphics, wrong logo, script/voice-over mismatch |

## Shipped vs Preview

- **Shipped** (public beta v0.1.0-alpha.5, free): desktop app for macOS (Apple Silicon, Intel) and Windows; 11 checks and 5 delivery targets; Resolve marker EDL (tested by hand in Resolve 21.2 free); Premiere CSV (import not yet verified); `lastlooks` CLI and `lastlooks mcp` server with 4 tools (build from source, see [Install](/docs/start/install/)).
- **Preview**: watch folders and batch scan, delivery checklist and client profiles, version compare and reference matching, evidence tools for AI and new MCP tools, LastLooks AI plugins.

Details: [Feature status](/docs/reference/status/).

## Privacy model

- Files are read locally with a bundled FFmpeg; results are written locally. Nothing is uploaded.
- No account, no engine telemetry, no API key.
- An AI app connected to `lastlooks mcp` receives what the tools return (JSON reports and, from `qc_inspect_timestamp`, a small 3-frame JPEG). That goes to its provider under your plan. LastLooks ships no LLM client, stores no API keys and bills no tokens.

## Next

[Install](/docs/start/install/) · [Quickstart: desktop app](/docs/start/quickstart-app/) · [Quickstart: CLI](/docs/start/quickstart-cli/) · [MCP server](/docs/ai/mcp-server/)
