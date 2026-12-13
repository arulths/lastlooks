---
title: "Changelog"
description: "What changed in each LastLooks release, newest first."
url: https://lastlooks.ca/changelog/
markdown_url: https://lastlooks.ca/changelog.md
json_url: https://lastlooks.ca/changelog.json
latest_version: 0.1.0-alpha.6
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Changelog

> What changed in each LastLooks release, newest first. Latest: v0.1.0-alpha.6 (2026-12-12). Bullets starting with **Developers:** are notes for developers.

## In development (not released yet)

### Added

- The desktop app gets a left-hand menu: Review (the single-file check you know) plus new Watch, Compare, Delivery and Profiles screens.
- Watch screen: add watch folders, follow the live queue, see each folder's results with verdicts, save a CSV summary and open any result in Review.
- Compare screen: pick the old and new export, say what was allowed to change, and see a timeline of expected and unexpected changes with before/after frames. Export markers (EDL or CSV) and a CSV of changes, and check the end card against an approved image.
- Delivery screen: build an editable checklist from a CSV, a shorthand pattern or the files already in the folder, optionally with a client profile. Results show missing, unexpected, wrong-spec, misnamed and QC-failing files, with a CSV export.
- Profiles screen: create and edit client profiles (delivery spec, required and forbidden text, approved end cards, approved script, default preset). Profiles are saved as files, so the CLI and your AI assistant use the same ones.
- Assistant screen: pick your assistant and copy its setup, or add LastLooks to Claude Desktop, Cursor, Gemini CLI, LM Studio or Codex CLI in one click. You see the change first, the old settings file is backed up, and other servers are left alone.
- Subtitle and caption checks, fully offline: SRT, WebVTT and subtitles inside the video. Flags overlaps, reading speed, line length, cue timing, cues past the end, lines that differ from the approved script, and missing languages. Social and broadcast limits built in; client profiles can set their own. Available in the CLI (`lastlooks subs`) and to your AI assistant; not yet shown in the app.
- Assistant findings in the app: what your AI assistant finds (a typo, an old logo, a wrong price) appears in Review as purple Content review items in the list, on the timeline and in the details pane, with the assistant's evidence. They can be dismissed like any issue, are included in marker exports, and are counted in Watch results. Findings follow the file even if it is copied or renamed.
- Your assistant now shows you the delivery checklist and must confirm it before a delivery check runs.
- Current limits: watch folders do not include subfolders, spreadsheets must be CSV (not XLSX), codec and container are not checked, and Compare picks files with a file dialog.
- **Developers:** `evals/agent/` runs an AI assistant through the five workflows against a synthetic kit with planted problems and scores caught, missed and false alarms, plus tokens and cost.

### Changed

- **Developers:** MCP tool results are compact JSON, so assistants use fewer tokens.

### Fixed

- Delivery checks use the loudness target from the checklist or client profile instead of the preset's.
- Version compare catches small on-screen text changes, such as a new price or a typo.
- Allowed and disallowed changes right next to each other are now reported separately.
- The end-card check catches small differences, such as a wrong price.

## v0.1.0-alpha.6 - 2026-12-12

### Added

- Watch folders: point LastLooks at your export folders and every finished export is checked once, automatically. Files still being written are left alone until they stop changing, and network drives are supported.
- Batch scanning: check a whole folder of exports in one go and get one summary.
- Delivery checklists: check a folder against what the client asked for and see missing files, unexpected files and exports with the wrong duration, size, aspect ratio, frame rate or loudness. Start from a deliverables spreadsheet, a short pattern like `Spot_{lang}_{dur}.mov : lang=EN,FR x dur=15s,30s`, or let LastLooks work out the expected set from the files you already have.
- Client profiles: save a client's delivery spec, required and forbidden text, approved end cards and approved script once, and reuse them on every project.
- Version compare: compare two versions of an export and see exactly what changed (picture, audio, timing or export settings) with timecodes. Say what was allowed to change, such as "only the last 3 seconds" or "audio must be identical", and everything else is flagged.
- End-card and logo check: confirm the end card or a logo matches the approved image.
- LastLooks AI: connect your own AI assistant to LastLooks to check what's in the picture and the script, such as spelling, prices, client names, language, missing disclaimers, placeholder graphics, watermarks and logos. It works through the open Model Context Protocol (MCP), with any assistant that supports it. LastLooks itself still never uploads anything; frames are only shared with an assistant you connect.
- The AI connection now comes inside the app: open the MCP panel and copy one config into Claude Desktop, Claude Code, Cursor, VS Code, Codex, Gemini CLI or LM Studio. Nothing extra to install. With a local model in LM Studio, AI checks stay on your machine too.
- Built-in AI workflows (check a delivery, compare versions, content check, set up a client profile, fix and re-check) are available in any assistant that supports MCP prompts, not only Claude.
- AI findings can be exported as purple "Content review" markers next to the technical markers, as a DaVinci Resolve EDL or a Premiere Pro marker CSV (Premiere import not yet verified).
- **Developers:** new commands `lastlooks watch`, `lastlooks manifest` and `lastlooks diff`; new MCP tools `qc_batch_scan`, `qc_checklist_from_table`, `qc_check_delivery`, `qc_compare_versions`, `qc_match_reference`, `qc_keyframes`, `qc_contact_sheet` and `qc_transcript`; `qc_export_markers` takes `findings` and `file_path`; MCP prompts for the five workflows; `as_file` on image tools for hosts without image support; `lastlooks mcp setup` prints configs for eight hosts; the `lastlooks` binary ships inside the app as a sidecar (`scripts/prepare_cli_sidecar.sh` for local builds); a Claude plugin with five workflow skills in `plugin/`; delivery checklist schema in `schemas/delivery-checklist.schema.json`.

## v0.1.0-alpha.5 - 2026-12-10

### Changed

- The app is now called LastLooks, with its new home at lastlooks.ca.
- Mac downloads are signed and notarized by Apple, so they open without security warnings.
- **Developers:** the command-line tool is now `lastlooks` (it was `vqc`).

## v0.1.0-alpha.4 - 2026-12-10

### Changed

- The Mac app now ships an LGPL-only FFmpeg build, with its license notices included in the app.

### Fixed

- Mac release builds no longer fail when signing details are missing.

## v0.1.0-alpha.3 - 2026-11-30

### Changed

- Exact 30 fps files are always treated as non-drop-frame, so markers land on the right frame.
- Marker export now asks you to confirm the timeline start when the file has no embedded timecode, instead of guessing and putting markers on the wrong frames.
- New app icon.

## v0.1.0-alpha.2 - 2026-11-30

### Fixed

- The Windows app now shows its icon everywhere, including the taskbar and installer.

## v0.1.0-alpha.1 - 2026-11-30

### Added

- First public alpha for Mac and Windows: drop in an export and LastLooks finds black flashes and gaps, frozen frames, silent gaps, dead audio channels, phase problems, loudness and true-peak issues, variable frame rate and spec problems, fully offline.
- Look at each flagged moment frame by frame before deciding.
- Export markers to DaVinci Resolve (EDL) and Premiere Pro (CSV) at the exact frame.
- **Developers:** a command-line tool and a local MCP server so AI assistants can run checks.
