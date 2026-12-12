---
title: "Feature status"
description: "Which LastLooks features are shipped and which are in Preview."
url: https://lastlooks.ca/docs/reference/status/
markdown_url: https://lastlooks.ca/docs/reference/status.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Feature status

> Which LastLooks features are shipped and which are in Preview.

Shipped means available in the public beta (v0.1.0-alpha.5). Preview means in development and not usable yet.

## Shipped

| Feature | Surfaces |
|---|---|
| 11 technical checks (black, freeze, silence, dead channel, phase, loudness, true peak, VFR, duration mismatch, spec mismatch) | App, CLI, MCP |
| 5 delivery targets: `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast` | App, CLI, MCP |
| Rules engine that suppresses head/tail fades and black-screen freezes, turns off freeze checks for slides, and reports likely end cards as info | App, CLI, MCP |
| `.videoqc.json` project config: thresholds, rule severities, ignore ranges, start timecode | App, CLI, MCP |
| Findings list, timeline, ±2s audio/video loop, 3-frame strip, dismiss, copy timecode, sessions | App |
| DaVinci Resolve marker EDL, with start timecode and drop-frame handling | App, CLI, MCP |
| Premiere Pro marker CSV (import not yet verified) | App, CLI, MCP |
| JSON report | App, CLI, MCP |
| 3-frame contact sheet | CLI (`inspect`), MCP (`qc_inspect_timestamp`) |
| Stateless stdio MCP server with `qc_list_presets`, `qc_scan_file`, `qc_inspect_timestamp`, `qc_export_markers` | `lastlooks mcp` |
| Installers for macOS Apple Silicon, macOS Intel, Windows x64 (Mac signed and notarized) | Downloads |

## Preview

| ID | Feature | Planned surface | Guide |
|---|---|---|---|
| F1 | Watch folders and batch scan | `lastlooks watch`, `qc_batch_scan` | [Watch folders](/docs/workflows/watch-folders/) |
| F2 | Delivery checklist from CSV, shorthand or filenames; missing, unexpected and wrong-spec files | `lastlooks manifest`, `qc_checklist_from_table`, `qc_check_delivery` | [Delivery checklist](/docs/workflows/delivery-checklist/) |
| F3 | Client profiles: spec, filename template, required text, references, script | Used by F2, F4, F6 | [Delivery checklist](/docs/workflows/delivery-checklist/#planned-client-profiles) |
| F4 | Version diff with timecodes and allow rules | `lastlooks diff`, `qc_compare_versions` | [Compare versions](/docs/workflows/compare-versions/) |
| F5 | Reference matching for end cards and logos | `lastlooks diff --reference`, `qc_match_reference` | [Compare versions](/docs/workflows/compare-versions/#planned-reference-matching) |
| F6 | Evidence for AI: keyframes, contact sheets, transcript | `qc_keyframes`, `qc_contact_sheet`, `qc_transcript` | [LastLooks AI](/docs/ai/) |
| F7 | New MCP tools for F1 to F6 | `lastlooks mcp` | [MCP server](/docs/ai/mcp-server/#planned-tools) |
| F8 | LastLooks AI plugins (Claude first; ChatGPT, Gemini and others planned) | AI apps | [LastLooks AI](/docs/ai/) |
| F9 | Desktop app views for watch, checklist and diff | App | none yet |

## Known limits of the beta

- Windows builds are unsigned: first launch needs a one-time SmartScreen approval.
- The `lastlooks` CLI is not in the installers.
- Premiere CSV import is not verified.
