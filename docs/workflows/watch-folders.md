---
title: "Watch folders and batch scan"
description: "Scan each finished export in a folder automatically, or check a whole folder in one go, with the lastlooks CLI or your AI assistant."
url: https://lastlooks.ca/docs/workflows/watch-folders/
markdown_url: https://lastlooks.ca/docs/workflows/watch-folders.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Watch folders and batch scan

> Scan each finished export in a folder automatically, or check a whole folder in one go, with the lastlooks CLI or your AI assistant.

Point `lastlooks watch` at your export folders and every finished export is checked once, automatically. Add `--once` to scan a folder's current contents and get one summary. Available since 0.1.0-alpha.6 from the CLI and through an AI assistant; app screens come in the next release.

## Watch a folder

```bash
lastlooks watch ~/Exports/Spot --preset client_review
```

| Behaviour | What happens |
|---|---|
| Finished exports only | Files still being written are left alone until they stop changing (`--settle-polls`, default 2 polls of `--interval-sec`, default 2 s). Temp and partial files and NLE cache folders are skipped |
| One at a time | One scan at a time, so scans do not compete with your editor or render |
| Network drives | Supported: the folder is polled, so shares that send no file events still work |
| Nothing written next to deliverables | State lives in a cache folder (`--state-dir`, macOS default `~/Library/Caches/lastlooks/watch`) |
| Restarts and reconnects | A file already scanned is not scanned again after a restart or when a network drive reconnects. A replaced file is scanned again |
| Notifications | `--notify` shows a macOS notification per result (best effort) |

Add `--recursive` for subfolders and `--json` for one JSON object per event.

## Batch scan a folder

```bash
lastlooks watch ~/Exports/Spot --once --recursive --report ./batch.json
```

Scans everything once, prints one summary and exits `0` (no errors), `1` (a file has errors) or `2` (runtime error). `--report` saves the batch report as JSON.

## With an AI assistant

The MCP tool `qc_batch_scan` (`folder`, `recursive?`, `preset?`) returns one compact verdict per file. Ask, for example: `Scan every export in /Users/me/Exports/Spot with the client_review preset and list the files that fail.` Setup: [MCP server](/docs/ai/mcp-server/).

## In the app (next release)

The **Watch** screen adds watch folders, shows the live queue and each folder's results with verdicts, saves a CSV summary and opens any result in Review. It watches top-level files only (no subfolders). See the [Changelog](/changelog/).

All flags: [CLI reference](/docs/reference/cli/#lastlooks-watch).
