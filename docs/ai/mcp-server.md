---
title: "MCP server"
description: "Connect the local lastlooks MCP server to Claude, Cursor or any MCP app, plus each tool's arguments and results."
url: https://lastlooks.ca/docs/ai/mcp-server/
markdown_url: https://lastlooks.ca/docs/ai/mcp-server.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# MCP server

> Connect the local lastlooks MCP server to Claude, Cursor or any MCP app, plus each tool's arguments and results.

`lastlooks mcp` is a local, stateless MCP server over stdio with four tools: `qc_list_presets`, `qc_scan_file`, `qc_inspect_timestamp`, `qc_export_markers`. It makes no network calls; your AI app decides what reaches its model.

## Requirements

- The `lastlooks` binary (not in the beta installers; see [Install](/docs/start/install/#the-lastlooks-cli-and-mcp-server)).
- `ffmpeg` and `ffprobe` it can find (same rules as the CLI).
- Any MCP host that runs local stdio servers: Claude Desktop, Claude Code, Cursor and others.

## Config snippet

`lastlooks mcp setup` prints an entry with the absolute path of the binary you ran:

```json
{
  "mcpServers": {
    "lastlooks": {
      "command": "/absolute/path/to/lastlooks",
      "args": ["mcp"]
    }
  }
}
```

The app's **Local AI** drawer shows a similar snippet; set `command` to the binary you built.

| Host | Setup |
|---|---|
| Claude Desktop | Add the entry inside `mcpServers` in `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows), then quit and reopen |
| Claude Code | `claude mcp add lastlooks -- /absolute/path/to/lastlooks mcp`, then `claude mcp list` to check |
| Cursor | Same entry in `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project) |
| Other apps | Point the app's MCP settings at the binary with the argument `mcp`. Not tested yet |

Example prompt in Claude Code: `Scan /Users/me/Exports/Spot_30s_EN_16x9_v3.mov with the youtube preset and export Resolve markers` (calls `qc_scan_file`, then `qc_export_markers`).

## Tools

Protocol version `2025-11-25`, server name `lastlooks`. No state between calls: pass a report back in when a tool needs one.

### `qc_list_presets`

No arguments.

| Returns | Content |
|---|---|
| `structuredContent.presets` | Array of preset objects (`id`, `name`, `summary`, `target_lufs`, `lufs_tolerance`, `max_true_peak_dbtp`, `required_sample_rate`, timing thresholds) |
| `structuredContent.checks` | Array of `{ code, label, description }` for all 11 checks |

### `qc_scan_file`

Scans a local file and returns the report JSON (never images).

| Argument | Type | Required | Notes |
|---|---|---|---|
| `file_path` | string | yes | Absolute path to a `.mov`, `.mp4`, `.mxf` or `.mkv` file |
| `preset` | string | no | `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast` or `custom`. Default: config preset, else `youtube` |
| `checks` | string[] | no | Only evaluate these issue codes |
| `ignore_head_tail_sec` | number ≥ 0 | no | Overrides the head/tail black grace |
| `config_path` | string | no | Path to a `.videoqc.json`; otherwise one next to the file is used |
| `start_timecode` | string | no | `HH:MM:SS:FF` (NDF) or `HH:MM:SS;FF` (DF, 29.97/59.94 only). Overrides embedded timecode |
| `include_suppressed` | boolean | no | Default `false`. Adds `suppressed_issues` |
| `export_markers` | object | no | `{ output_path, format, min_severity? }`; `format` is `resolve_edl` or `premiere_csv`; `min_severity` is `error`, `warning` or `info` |

| Returns | Content |
|---|---|
| `structuredContent` | The full [report](/docs/reference/report-json/) |
| `content[]` | The report as pretty-printed text. If marker export failed, the first item is `Marker export failed: ...` and `isError` is `true`; the report is still included |

### `qc_inspect_timestamp`

Returns a 3-frame JPEG contact sheet (previous, target, next).

| Argument | Type | Required | Notes |
|---|---|---|---|
| `file_path` | string | yes | Absolute path |
| `timestamp_sec` | number ≥ 0 | one of these two | Seconds from file start. Wins if both are given |
| `timecode` | string | one of these two | SMPTE timecode, for example `01:01:42:00` or `01:01:00;02` |
| `start_timecode` | string | no | Timeline start used to resolve `timecode` |
| `max_width` | integer 480–1920 | no | Default `1280` |

| Returns | Content |
|---|---|
| `content[0]` | Text: `3-frame contact sheet (frame-1 \| target \| frame+1) around <seconds>s` |
| `content[1]` | Image, `image/jpeg`, base64 |

### `qc_export_markers`

Writes a marker file from a report given inline or as a path.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `report_json` | object | one of these two | A full report from `qc_scan_file` |
| `report_path` | string | one of these two | Path to a saved report JSON file |
| `output_path` | string | yes | Where to write the marker file. Use an absolute path |
| `format` | string | yes | `resolve_edl` or `premiere_csv` (Premiere import not yet verified) |
| `start_timecode` | string | no | Re-labels every timecode without rescanning. Refused if the scan used `ignore_ranges` and the start differs |
| `issue_ids` | string[] | no | Only these finding IDs, for example `["iss_002", "iss_004"]` |
| `min_severity` | string | no | `error`, `warning` or `info` |

Returns `structuredContent`: `{ "output_path": "...", "format": "resolve_edl", "exported_markers": 3 }`. Refused when `file.timecode_source` is `assumed`; the error says to set `start_timecode`.

### Errors

Tool failures return `isError: true` with text, for example `Missing required argument: file_path`, `FFmpeg/FFprobe not found: ...`, `Unknown MCP tool: ...`. Malformed JSON-RPC: `-32700`; unknown method: `-32601`.

## Planned tools

:::caution[Preview]
In development (F1 to F7), not in the current server. Names come from the product plan and may change; arguments are not defined yet.
:::

| Tool | Planned result |
|---|---|
| `qc_batch_scan` | Per-file verdict summary for a folder |
| `qc_checklist_from_table` | Checklist JSON from a CSV, shorthand or folder inference (offline parsing) |
| `qc_check_delivery` | Reconciliation report for a folder and checklist (and client profile) |
| `qc_compare_versions` | Changed segments between two files, with allow-rule results |
| `qc_match_reference` | Match score and frame for a reference image |
| `qc_keyframes` | Compact list of shot keyframes (timecode, text likelihood, changed or not); no images |
| `qc_contact_sheet` | One JPEG of up to 12 chosen frames with a timecode legend |
| `qc_transcript` | Transcript with timecodes if a local source exists (a local whisper binary or a supplied `.srt` or `.vtt`), otherwise a clear "unavailable" |

## Test by hand

One JSON-RPC message per line on stdin:

```bash
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | lastlooks mcp
```
