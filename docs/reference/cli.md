---
title: "CLI reference"
description: "Every lastlooks subcommand, flag, default and exit code."
url: https://lastlooks.ca/docs/reference/cli/
markdown_url: https://lastlooks.ca/docs/reference/cli.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# CLI reference

> Every lastlooks subcommand, flag, default and exit code.

`lastlooks` has seven subcommands; `watch`, `manifest` and `diff` are Preview placeholders. Built-in help: `lastlooks --help` or `lastlooks <subcommand> --help`.

| Subcommand | Status | Purpose |
|---|---|---|
| `scan` | Shipped | Scan a local video export for technical defects |
| `inspect` | Shipped | Save a 3-frame JPEG contact sheet around a timecode |
| `presets` | Shipped | List built-in delivery presets |
| `mcp` | Shipped | Run the stdio MCP server; `mcp setup` prints host config |
| `watch` | Preview placeholder | Watch folders and scan each finished export once |
| `manifest` | Preview placeholder | Reconcile a folder of exports against a delivery manifest |
| `diff` | Preview placeholder | Compare two versions of an export |

Global flags: `--help`, `--version`.

## `lastlooks scan`

```bash
lastlooks scan <FILE> [OPTIONS]
```

| Argument / flag | Value | Default | Description |
|---|---|---|---|
| `<FILE>` | path | required | Video file: `.mov`, `.mp4`, `.mxf`, `.mkv` |
| `--preset` | `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast` | config preset, else `youtube` | Delivery target |
| `--config` | path | `.videoqc.json` next to the file, if present | Project config |
| `--ignore-head-tail` | seconds | preset value | Head/tail black and silence grace |
| `--start-tc` | `HH:MM:SS:FF` or `'HH:MM:SS;FF'` | embedded timecode | Timeline start. Overrides embedded timecode. Needed for marker export when the file has none |
| `--json` | flag | off | Print the report as JSON instead of text |
| `--include-suppressed` | flag | off | Include candidates the rules engine filtered out |
| `--export-markers` | path | none | Write timeline markers to this file |
| `--marker-format` | `resolve_edl`, `premiere_csv` | `resolve_edl` | Marker file format |
| `--marker-min-severity` | `error`, `warning`, `info` | all | Lowest severity to write as a marker |

Exit codes:

| Code | Meaning |
|---|---|
| 0 | Verdict `pass` or `warn` |
| 1 | Verdict `fail` (at least one error) |
| 2 | The scan failed, or marker export failed. When only the export fails, the report is still printed |

With `--export-markers` and without `--json`, stderr gets a line such as `Exported 3 timeline marker(s) to ./markers.edl`.

## `lastlooks inspect`

```bash
lastlooks inspect <FILE> (--tc <TIMECODE> | --sec <SECONDS>) --out <JPEG> [OPTIONS]
```

| Argument / flag | Value | Default | Description |
|---|---|---|---|
| `<FILE>` | path | required | Video file |
| `--tc` | SMPTE timecode | none | Timecode to inspect, for example `01:01:42:00` or `01:01:00;02` |
| `--start-tc` | timecode | embedded timecode, then `.videoqc.json` | Timeline start used to resolve `--tc` |
| `--sec` | seconds | none | Elapsed time to inspect. Wins over `--tc` |
| `--out` | path | required | Output JPEG. Missing folders are created |
| `--max-width` | pixels | `1280` | Maximum width of the contact sheet |

One of `--tc` or `--sec` is required. The JPEG shows previous, target and next frame side by side. Success prints `Saved 3-frame contact sheet around <seconds>s to <path>` and exits `0`; errors exit `2`.

## `lastlooks presets`

```bash
lastlooks presets [--json]
```

Prints each preset's ID, name, loudness target, tolerance and true-peak ceiling; `--json` prints full objects. Values: [Delivery targets](/docs/checks/presets/).

## `lastlooks mcp`

```bash
lastlooks mcp          # run the stdio MCP server
lastlooks mcp setup    # print a config snippet for MCP hosts
```

JSON-RPC on stdin; only JSON-RPC on stdout. Tools: [MCP server](/docs/ai/mcp-server/).

## Preview subcommands

:::caution[Preview]
Placeholders for features in development: no flags yet, print `not implemented yet`, exit `2`.
:::

| Subcommand | Planned purpose | Guide |
|---|---|---|
| `lastlooks watch` | Watch folders and scan each finished export once; batch mode planned as `--once` | [Watch folders](/docs/workflows/watch-folders/) |
| `lastlooks manifest` | Reconcile a folder of exports against a delivery manifest (CSV) and client profile | [Delivery checklist](/docs/workflows/delivery-checklist/) |
| `lastlooks diff` | Compare two versions of an export and report what changed | [Compare versions](/docs/workflows/compare-versions/) |

## Environment variables

| Variable | Effect |
|---|---|
| `VQC_FFMPEG_PATH` | Path to the `ffmpeg` binary to use |
| `VQC_FFPROBE_PATH` | Path to the `ffprobe` binary to use |

If unset: next to the executable, then `.tools/bin` folders, then `PATH`.
