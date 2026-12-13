---
title: "Feature status"
description: "Which LastLooks features are shipped, where you can use them, and what is still coming."
url: https://lastlooks.ca/docs/reference/status/
markdown_url: https://lastlooks.ca/docs/reference/status.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Feature status

> Which LastLooks features are shipped, where you can use them, and what is still coming.

Shipped means available in the current public beta; the version and release notes are in the [Changelog](/changelog/). Coming soon means not released yet.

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
| `lastlooks` CLI and MCP server inside the app, with a **Local AI** panel that shows the config to copy | App |
| Installers for macOS Apple Silicon, macOS Intel, Windows x64 (Mac signed and notarized) | Downloads |

### New in 0.1.0-alpha.6

These work from the `lastlooks` CLI and through an AI assistant connected to the [MCP server](/docs/ai/mcp-server/). App screens for them come in the next release.

| ID | Feature | CLI | MCP | Guide |
|---|---|---|---|---|
| F1 | Watch folders and batch scan | `lastlooks watch`, `watch --once` | `qc_batch_scan` | [Watch folders](/docs/workflows/watch-folders/) |
| F2 | Delivery checklist from a CSV, shorthand or existing filenames: missing, unexpected, misnamed and wrong-spec files | `lastlooks manifest` | `qc_checklist_from_table`, `qc_check_delivery` | [Delivery checklist](/docs/workflows/delivery-checklist/) |
| F3 | Client profiles: delivery spec, filename template, required and forbidden text, approved end cards, approved script | `manifest --profile` | `qc_check_delivery` `profile` | [Client profiles](/docs/workflows/delivery-checklist/#client-profiles) |
| F4 | Version compare with timecodes and allow rules | `lastlooks diff` | `qc_compare_versions` | [Compare versions](/docs/workflows/compare-versions/) |
| F5 | End-card and logo check against an approved image | `diff --reference` | `qc_match_reference` | [Compare versions](/docs/workflows/compare-versions/#end-card-and-logo-check) |
| F6 | Evidence for AI: shot keyframes, labelled contact sheets, transcripts | none | `qc_keyframes`, `qc_contact_sheet`, `qc_transcript` | [LastLooks AI](/docs/ai/) |
| F7 | 8 new MCP tools and 5 workflows as MCP prompts | `lastlooks mcp` | all | [MCP server](/docs/ai/mcp-server/) |
| F8 | LastLooks AI: content checks by your own assistant (spelling, names, prices, disclaimers, logos, script) | none | all | [LastLooks AI](/docs/ai/) |

## Coming soon

| ID | Feature | Today |
|---|---|---|
| F9 | Desktop app screens for watch folders, delivery checklists, client profiles and version compare: next release ([Changelog](/changelog/)) | Use the CLI or an AI assistant |
| | ChatGPT support | ChatGPT connects only to remote MCP servers; the LastLooks server is local. Use another [supported assistant](/docs/ai/mcp-server/#supported-assistants) |

## Known limits of the beta

- Windows builds are unsigned: first launch needs a one-time SmartScreen approval.
- Premiere CSV import is not verified, including the purple "Content review" markers from AI findings.
- Some hosts were not checked for MCP prompts or images; see [Supported assistants](/docs/ai/mcp-server/#supported-assistants).
