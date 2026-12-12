---
title: "Watch folders and batch scan"
description: "Planned automatic scanning of each finished export in a folder, plus batch mode."
url: https://lastlooks.ca/docs/workflows/watch-folders/
markdown_url: https://lastlooks.ca/docs/workflows/watch-folders.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Watch folders and batch scan

> Planned automatic scanning of each finished export in a folder, plus batch mode.

:::caution[Preview]
In development, not in the current beta; details may change. `lastlooks watch` prints `not implemented yet` and exits `2`.
:::

Watch folders (F1) will scan each finished export landing in a folder once; batch mode will scan a folder's current contents and stop.

## Planned behaviour

| Behaviour | Plan |
|---|---|
| Detecting a finished export | Polls the folder and waits until a file stops growing ("settle detection"), so half-written renders are not scanned |
| Queue | One file at a time, so scans do not compete with your editor or render |
| State | Kept outside the watched folder, so nothing is written next to your deliverables |
| Restarts and reconnects | A file already scanned is not scanned again after a restart or after a network drive reconnects |
| Batch mode | Scan a folder once and exit (planned flag: `--once`) |

## Planned surfaces

| Surface | Name | Status |
|---|---|---|
| CLI | `lastlooks watch` | Placeholder subcommand; flags not defined yet |
| MCP | `qc_batch_scan`: per-file verdict summary for a folder | Planned |
| Desktop app | Watch-folder view | Planned, after the CLI |

## What works today

Loop over a folder with `lastlooks scan`: see [Quickstart: CLI](/docs/start/quickstart-cli/#use-it-in-a-script).
