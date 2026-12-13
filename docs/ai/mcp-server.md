---
title: "MCP server"
description: "Connect the LastLooks MCP server that ships inside the app to Claude, Cursor, VS Code, Codex, Gemini CLI or LM Studio, plus every tool and workflow."
url: https://lastlooks.ca/docs/ai/mcp-server/
markdown_url: https://lastlooks.ca/docs/ai/mcp-server.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# MCP server

> Connect the LastLooks MCP server that ships inside the app to Claude, Cursor, VS Code, Codex, Gemini CLI or LM Studio, plus every tool and workflow.

`lastlooks mcp` is a local, stateless MCP server over stdio. It ships inside the LastLooks app: open the app's **Local AI** panel, copy the config, paste it into your assistant. Nothing extra to download or build. It has 12 tools and 5 workflows (MCP prompts), and it makes no network calls; your assistant decides what reaches its model.

## Connect your assistant

1. In LastLooks, click **Local AI** in the header (or **Local AI / MCP** on the start screen).
2. Click **Copy JSON**. The config already points at the `lastlooks` binary inside the app:

```json
{
  "mcpServers": {
    "lastlooks": {
      "command": "/Applications/LastLooks.app/Contents/MacOS/lastlooks",
      "args": ["mcp"]
    }
  }
}
```

3. Paste it where your assistant keeps MCP servers (table below) and restart the assistant.

For hosts with a different format (VS Code, Codex CLI, Claude Code commands), run the bundled binary with `mcp setup`. It prints a ready-to-paste entry for every host below, with the binary's real path:

```bash
/Applications/LastLooks.app/Contents/MacOS/lastlooks mcp setup
```

On Windows the binary is `lastlooks.exe` in the LastLooks install folder; the **Local AI** panel shows the exact path.

## Supported assistants

LastLooks works with any assistant that supports local (stdio) MCP servers. These were checked:

| Assistant | Where the config goes | Workflows (MCP prompts) | Images in tool results |
|---|---|---|---|
| Claude Desktop | Settings > Developer > Edit Config (`claude_desktop_config.json`), inside `mcpServers` | not checked | yes |
| Claude Code | `claude mcp add --transport stdio --scope user lastlooks -- <path-to-lastlooks> mcp` | yes: `/lastlooks:check-delivery` | yes |
| Cursor | `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project), inside `mcpServers` | yes | yes |
| VS Code (Copilot) | `.vscode/mcp.json` or the user-profile `mcp.json`, inside `servers` with `"type": "stdio"` | not checked | not checked |
| Codex CLI | `codex mcp add lastlooks -- <path-to-lastlooks> mcp`, or `[mcp_servers.lastlooks]` in `~/.codex/config.toml` | not checked | not checked |
| Gemini CLI | `gemini mcp add --scope user lastlooks <path-to-lastlooks> mcp`, or `mcpServers` in `~/.gemini/settings.json` | yes: `/check-delivery` | yes |
| LM Studio | Program tab > Install > Edit `mcp.json`, inside `mcpServers` | not checked | depends on the loaded model |
| Other stdio hosts | command: the binary, args: `["mcp"]` | if the host supports MCP prompts | if the host and model do |

"Not checked" means the host's documentation did not say; try it. Without prompt support, paste the workflow text into the host's instructions instead. Without image support, pass `as_file: true` to the image tools to get a JPEG path.

:::note[ChatGPT is not supported yet]
ChatGPT connects only to remote MCP servers. The LastLooks server runs locally on your computer, so ChatGPT cannot reach it. Use one of the assistants above.
:::

If checks fail with `FFmpeg/FFprobe not found`, the host started the server without your shell `PATH`: add `VQC_FFMPEG_PATH` and `VQC_FFPROBE_PATH` to the server's `env` in the host config.

## Privacy

- The LastLooks app never uploads anything, with or without an assistant.
- When you connect an assistant, it sends tool results (JSON, and frames from `qc_contact_sheet` and `qc_inspect_timestamp`) to its model provider under your plan and its terms. Never the video file.
- With a local model (LM Studio), everything stays on your machine. Vision checks need a local model with image input.
- `as_file: true` keeps frames out of the conversation unless you attach them.

## Workflows (MCP prompts)

Five built-in workflows, served as MCP prompts so any host with prompt support lists them. In Claude Code they are also available as plugin skills.

| Prompt | Arguments | What it does |
|---|---|---|
| `check-delivery` | `folder`, `brief` | Turns a brief, email, spreadsheet or shorthand into a delivery checklist, shows it to you, then runs `qc_check_delivery` |
| `compare-versions` | `old`, `new`, `notes` | Derives allow rules from the client's notes, runs `qc_compare_versions`, looks only at unexpected changes |
| `semantic-check` | `path`, `profile` | Reads on-screen text and content on a few chosen frames: spelling, names, prices, disclaimers, language, placeholder graphics, watermarks, logos, script |
| `setup-client-profile` | `client` | Interviews you and writes a [client profile](/docs/workflows/delivery-checklist/#client-profiles) JSON |
| `fix-loop` | `path`, `nle` | Exports findings as NLE markers, then re-checks the re-export |

## Tools

Protocol version `2025-11-25`, server name `lastlooks`. Every result has a plain-text block (compact JSON); `structuredContent` is extra for hosts that read it. No state between calls: pass a report back in when a tool needs one.

| Tool | Returns images | Purpose |
|---|---|---|
| `qc_list_presets` | no | Delivery presets and the 11 check codes |
| `qc_scan_file` | no | Technical QC of one file |
| `qc_inspect_timestamp` | yes | 3-frame contact sheet around a moment |
| `qc_export_markers` | no | Resolve EDL or Premiere CSV from findings |
| `qc_batch_scan` | no | Technical QC of every video in a folder |
| `qc_checklist_from_table` | no | Delivery checklist from a CSV, shorthand or existing filenames |
| `qc_check_delivery` | no | Folder vs checklist (and client profile): missing, unexpected, misnamed, wrong spec |
| `qc_compare_versions` | no | What changed between two versions, with allow rules |
| `qc_match_reference` | no | Does a frame match an approved end card or logo |
| `qc_keyframes` | no | Text-only list of frames worth looking at |
| `qc_contact_sheet` | yes | One JPEG of up to 12 chosen frames with a timecode legend |
| `qc_transcript` | no | Timed transcript from a sidecar or a local whisper.cpp |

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
| `content[]` | The report as text. If marker export failed, the first item is `Marker export failed: ...` and `isError` is `true`; the report is still included |

### `qc_inspect_timestamp`

Returns a 3-frame JPEG contact sheet (previous, target, next).

| Argument | Type | Required | Notes |
|---|---|---|---|
| `file_path` | string | yes | Absolute path |
| `timestamp_sec` | number ≥ 0 | one of these two | Seconds from file start. Wins if both are given |
| `timecode` | string | one of these two | SMPTE timecode, for example `01:01:42:00` or `01:01:00;02` |
| `start_timecode` | string | no | Timeline start used to resolve `timecode` |
| `max_width` | integer 480–1920 | no | Default `1280` |
| `as_file` | boolean | no | Write the JPEG to disk and return its path instead of image data |
| `out` | string | no | Where to write the JPEG with `as_file` |

### `qc_export_markers`

Writes a marker file from a report, or from your assistant's own findings.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `report_json` | object | one of these three | A full report from `qc_scan_file` |
| `report_path` | string | one of these three | Path to a saved report JSON file |
| `file_path` | string | one of these three | The video, when you export only `findings` (no report). Start timecode and frame rate are read from the file |
| `findings` | object[] | no | Your assistant's content findings `[{ sec or tc, note, severity? }]`, added as purple "Content review" markers |
| `output_path` | string | yes | Where to write the marker file. Use an absolute path |
| `format` | string | yes | `resolve_edl` or `premiere_csv` (Premiere import not yet verified) |
| `start_timecode` | string | no | Re-labels every timecode without rescanning. Refused if the scan used `ignore_ranges` and the start differs |
| `issue_ids` | string[] | no | Only these finding IDs, for example `["iss_002", "iss_004"]` |
| `min_severity` | string | no | `error`, `warning` or `info` |

Returns `{ "output_path": "...", "format": "resolve_edl", "exported_markers": 3 }`. Refused when `file.timecode_source` is `assumed`; the error says to set `start_timecode`.

### Delivery, diff and evidence tools

| Tool | Arguments |
|---|---|
| `qc_batch_scan` | `folder`, `recursive?`, `preset?` |
| `qc_checklist_from_table` | one of `path` (CSV/TSV sheet), `text` (shorthand, see [Delivery checklist](/docs/workflows/delivery-checklist/#shorthand)) or `folder` (infer from filenames) |
| `qc_check_delivery` | `folder`, `checklist` (JSON object or path), `profile?` (path), `qc?` (also run technical QC), `preset?` |
| `qc_compare_versions` | `old`, `new`, `allow` (for example `["last:3s", "01:00:27:00-01:00:30:00"]`), `picture?`, `audio?`, `timing?`, `spec?` (`identical`, `any` or `regions`) |
| `qc_match_reference` | `path`, `reference` (image path), `at?` (`first`, `last`, a timecode, seconds or a window), `region?` (`x,y,w,h` fractions), `threshold?` (default `0.8`) |
| `qc_keyframes` | `path`, `max?` (default `24`), `old?` (a baseline version: only changed shots) |
| `qc_contact_sheet` | `path`, `frames` (up to 12 times in seconds), `ids?` (keyframe IDs for the legend), `max_tile_w?` (up to 512), `as_file?`, `out?` |
| `qc_transcript` | `path`, `sidecar?` (`.srt`, `.vtt` or `.txt`) |

`qc_transcript` reads a same-name `.srt`, `.vtt` or `.txt` next to the video. To transcribe locally instead, set `LASTLOOKS_WHISPER` (a whisper.cpp binary) and `LASTLOOKS_WHISPER_MODEL` (a ggml model file you downloaded) in the server's `env`. LastLooks never downloads models.

### Token budget

- Text tools first: `qc_scan_file`, `qc_batch_scan`, `qc_check_delivery`, `qc_compare_versions`, `qc_keyframes` and `qc_transcript` never return images.
- One contact sheet (up to 12 tiles, 512 px each, roughly 2,400 image tokens for 16:9) per file is usually enough; `max_tile_w` down to 160 makes it smaller.
- With a previous version, pass `old` to `qc_keyframes` so only changed shots are offered.
- Small local models: `max` 8 to 12 on `qc_keyframes`, `as_file: true` for images, one deliverable at a time.

### Errors

Tool failures return `isError: true` with text, for example `Missing required argument: file_path`, `FFmpeg/FFprobe not found: ...`, `Unknown MCP tool: ...`. Malformed JSON-RPC: `-32700`; unknown method: `-32601`.

## Test by hand

One JSON-RPC message per line on stdin:

```bash
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | lastlooks mcp
```
