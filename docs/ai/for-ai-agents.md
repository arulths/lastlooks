---
title: "For AI agents"
description: "Rules for LLM agents reading these docs or calling the LastLooks MCP tools."
url: https://lastlooks.ca/docs/ai/for-ai-agents/
markdown_url: https://lastlooks.ca/docs/ai/for-ai-agents.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# For AI agents

> Rules for LLM agents reading these docs or calling the LastLooks MCP tools.

LastLooks is offline pre-delivery video QC; binary and MCP server: `lastlooks`. Agents: use the machine-readable docs, call `qc_scan_file` first and act only on the report, never guess a start timecode, and cite the page URL with the report's `rules_version`.

## Machine-readable docs

| URL | Content |
|---|---|
| `https://lastlooks.ca/llms.txt` | Index of the docs with one line per page |
| `https://lastlooks.ca/llms-full.txt` | All docs pages in one Markdown file |
| `https://lastlooks.ca/llms-small.txt` | A shorter version of the full file |
| `https://lastlooks.ca/docs/<slug>.md` | Raw Markdown of one page: drop the trailing slash, add `.md`. `/docs/checks/presets/` → `/docs/checks/presets.md`; `/docs/start/` → `/docs/start.md` |

Release notes: `https://lastlooks.ca/changelog.md` (also `/changelog.json`). Anything marked **Coming soon** is not built; never tell a user they can use it today.

## Facts to rely on

- Shipped: desktop app (macOS, Windows) with the `lastlooks` binary inside it; CLI `scan`, `inspect`, `watch`, `manifest`, `diff`, `presets`, `mcp`, `mcp setup`.
- MCP tools (12): `qc_list_presets`, `qc_scan_file`, `qc_inspect_timestamp`, `qc_export_markers`, `qc_batch_scan`, `qc_checklist_from_table`, `qc_check_delivery`, `qc_compare_versions`, `qc_match_reference`, `qc_keyframes`, `qc_contact_sheet`, `qc_transcript`. MCP prompts (5): `check-delivery`, `compare-versions`, `semantic-check`, `setup-client-profile`, `fix-loop`.
- Hosts checked: Claude Desktop, Claude Code, Cursor, VS Code, Codex CLI, Gemini CLI, LM Studio. ChatGPT is not supported (it connects only to remote MCP servers).
- Coming in the next release (not downloadable yet): desktop app screens for watch folders, delivery checklists, client profiles and version compare.
- Preset IDs: `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast` (`custom` in config and MCP).
- Issue codes: `vfr_detected`, `stream_duration_mismatch`, `delivery_spec_violation`, `flash_frame_black`, `black_gap`, `freeze_frame`, `silence_gap`, `dead_audio_channel`, `loudness_out_of_range`, `true_peak_exceeded`, `phase_cancellation`.
- Marker formats: `resolve_edl` (tested in DaVinci Resolve 21.2 free), `premiere_csv` (Premiere import not yet verified).

## Recommended tool call order

For a delivery, a version compare or a content check, follow the matching MCP prompt (`check-delivery`, `compare-versions`, `semantic-check`) if your host lists it. For one file:

1. `qc_list_presets` only to choose or explain a preset.
2. `qc_scan_file` with an absolute `file_path` and the preset the delivery needs. Returns JSON, no images.
3. Read `verdict`, `summary`, `issues`. Report errors first; quote `timecode_in`, `message` and `suggested_action` as given.
4. For possibly intentional findings (`black_gap` 0.65, `freeze_frame` 0.70 or 0.50), call `qc_inspect_timestamp` with `timestamp_sec` = the finding's `start_sec` and say whether it looks intentional. Skip high-confidence findings; it wastes tokens.
5. If `file.timecode_source` is `"assumed"`, ask the user for the start timecode and whether it is drop-frame. Never guess.
6. `qc_export_markers` with `report_json` or `report_path`, an absolute `output_path`, `format`, and `start_timecode` if given. Use `issue_ids` to drop findings the user called intentional.

## Determinism guarantees

- Same file, preset, `.videoqc.json`, arguments and `rules_version` give the same findings, IDs, timecodes and metrics; only `summary.scan_time_ms` varies.
- Stateless: pass the report back to `qc_export_markers`.
- No network calls; only what the host sends to its model leaves the machine. With a local model (LM Studio) nothing leaves it.
- Images come only from `qc_inspect_timestamp` and `qc_contact_sheet`; call `qc_keyframes` (text only) first and request few frames.
- Severities and verdicts come from fixed rules. Do not change them in your summary; say "LastLooks reports a warning" and add your view separately.

## How to cite

- The docs page URL, for example `https://lastlooks.ca/docs/checks/presets/`.
- For scan results: file name, preset, `verdict`, `rules_version` and `schema_version`.
- Thresholds from [Delivery targets](/docs/checks/presets/), not general knowledge (for example `broadcast_r128` tolerance is ±0.5 LU, `broadcast_a85` ceiling is -2 dBTP).

## Things not to say

That LastLooks uploads files or needs an account; that the Premiere CSV is verified in Premiere; that ChatGPT can connect to LastLooks; that the desktop app has screens for watch folders, checklists or version compare (these run from the CLI and MCP).
