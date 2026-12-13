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

`lastlooks` ships inside the desktop app ([where to find it](/docs/start/install/#the-lastlooks-cli-and-mcp-server)) and has seven subcommands. Built-in help: `lastlooks --help` or `lastlooks <subcommand> --help`.

| Subcommand | Purpose |
|---|---|
| `scan` | Scan a local video export for technical defects |
| `inspect` | Save a 3-frame JPEG contact sheet around a timecode |
| `watch` | Watch folders and scan each finished export once; `--once` for a batch scan |
| `manifest` | Reconcile a folder of exports against a delivery checklist and client profile |
| `diff` | Compare two versions of an export, or match an approved end card or logo |
| `presets` | List built-in delivery presets |
| `mcp` | Run the stdio MCP server; `mcp setup` prints host configs |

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

## `lastlooks watch`

```bash
lastlooks watch [OPTIONS] <FOLDERS>...
```

Polls the folders (network drives included) and scans each finished export once, one at a time. A file counts as finished when it stops changing; temp and partial files and NLE cache folders are skipped. State is kept outside the watched folders, so nothing is written next to your deliverables, and restarts or reconnecting a share do not rescan known files. A replaced file is scanned again.

| Argument / flag | Value | Default | Description |
|---|---|---|---|
| `<FOLDERS>...` | paths | required | Folders to watch or scan |
| `--once` | flag | off | Scan everything once and exit (batch scan) |
| `--recursive` | flag | off | Include subfolders |
| `--preset` | `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast` | config preset, else `youtube` | Delivery preset |
| `--json` | flag | off | JSON: one object per event; the full report with `--once` |
| `--interval-sec` | seconds | `2` | Seconds between polls |
| `--settle-polls` | count | `2` | Consecutive unchanged polls before a file counts as finished |
| `--state-dir` | path | `~/Library/Caches/lastlooks/watch` (macOS) | Where watch state is kept |
| `--report` | path | none | With `--once`: write the batch report here as JSON |
| `--notify` | flag | off | Show a macOS notification for each result (best effort) |

Exit codes with `--once`: `0` no errors, `1` any file has errors, `2` runtime error. Guide: [Watch folders](/docs/workflows/watch-folders/).

## `lastlooks manifest`

```bash
lastlooks manifest [OPTIONS] <FOLDER>
```

| Argument / flag | Value | Default | Description |
|---|---|---|---|
| `<FOLDER>` | path | required | Folder of exported deliverables |
| `--checklist` | path | none | Checklist file: `.json`, `.csv`/`.tsv`, or `.txt` [shorthand](/docs/workflows/delivery-checklist/#shorthand) |
| `--infer` | flag | off | Propose a checklist from the filenames already in the folder and show what is missing |
| `--profile` | path | none | Client profile JSON (overrides the checklist's own `profile`) |
| `--qc` | flag | off | Also run technical QC on every matched file |
| `--preset` | `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast` | config preset, else `youtube` | Delivery preset for the QC scan |
| `--json` | flag | off | Print the reconciliation report as compact JSON |
| `--write-checklist` | path | none | Save the checklist (before the profile is applied) as JSON |

Exit codes: `0` nothing missing, misnamed, mismatched or failing QC; `1` problems found; `2` runtime error. Guide: [Delivery checklist](/docs/workflows/delivery-checklist/).

## `lastlooks diff`

```bash
lastlooks diff [OPTIONS] <OLD> <NEW>
```

| Argument / flag | Value | Default | Description |
|---|---|---|---|
| `<OLD>` | path | required | The earlier (approved) version |
| `<NEW>` | path | required | The new version to check |
| `--allow-region` | span | none | Span of the new file where changes are expected: `last:3s`, `first:2s`, `01:00:27:00-01:00:30:00` or `12.5-15s`. Repeatable. Timecodes are timeline timecode (include the start, for example `01:00:27:00`); seconds are elapsed from the head |
| `--picture` | `identical`, `any` | only in allowed regions | Picture changes |
| `--audio` | `identical`, `any` | only in allowed regions | Audio changes |
| `--timing` | `identical`, `any` | only in allowed regions | Inserted or removed frames |
| `--spec` | `identical`, `any` | only bitrate may change | Spec changes (resolution, frame rate, codec, channels and so on) |
| `--reference` | image path | none | Approved reference image (PNG or JPEG) to match against the new file |
| `--at` | `last`, `first`, timecode, seconds or `START-END` | `last` | Where to match the reference. `last`/`first`: best non-black frame of the last/first 3 s |
| `--region` | `x,y,w,h` | whole frame | Compare only this part of the frame, as fractions (for example `0.7,0.8,0.3,0.2`) |
| `--threshold` | 0 to 1 | `0.8` | Minimum reference score to count as a match |
| `--frame-step` | count | `1` | Analyze every Nth frame (faster, coarser timing) |
| `--json` | flag | off | Print machine-readable JSON |

Exit codes: `0` no unexpected changes (and the reference matched), `1` otherwise, `2` runtime error. Guide: [Compare versions](/docs/workflows/compare-versions/).

## `lastlooks presets`

```bash
lastlooks presets [--json]
```

Prints each preset's ID, name, loudness target, tolerance and true-peak ceiling; `--json` prints full objects. Values: [Delivery targets](/docs/checks/presets/).

## `lastlooks mcp`

```bash
lastlooks mcp          # run the stdio MCP server
lastlooks mcp setup    # print ready-to-paste configs for MCP hosts
```

`lastlooks mcp` reads JSON-RPC on stdin and writes only JSON-RPC on stdout. Tools and workflows: [MCP server](/docs/ai/mcp-server/).

`lastlooks mcp setup` takes no flags. It prints entries with the binary's absolute path for Claude Desktop, Claude Code, Cursor, VS Code, Codex CLI, Gemini CLI, LM Studio and any other stdio host, plus notes on FFmpeg paths, the five workflows (MCP prompts) and `as_file` for hosts without image input.

## Environment variables

| Variable | Effect |
|---|---|
| `VQC_FFMPEG_PATH` | Path to the `ffmpeg` binary to use |
| `VQC_FFPROBE_PATH` | Path to the `ffprobe` binary to use |
| `LASTLOOKS_WHISPER`, `LASTLOOKS_WHISPER_MODEL` | whisper.cpp binary and ggml model for local transcripts (`qc_transcript`); both required |

If unset: next to the executable, then `.tools/bin` folders, then `PATH`.
