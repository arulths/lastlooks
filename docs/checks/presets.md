---
title: "Delivery targets (presets)"
description: "Loudness, true-peak, spec and timing thresholds of each LastLooks delivery target."
url: https://lastlooks.ca/docs/checks/presets/
markdown_url: https://lastlooks.ca/docs/checks/presets.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Delivery targets (presets)

> Loudness, true-peak, spec and timing thresholds of each LastLooks delivery target.

A preset sets the loudness target, true-peak ceiling, required specs and timing thresholds. Pick one in the app, with `--preset` (CLI), `preset` (MCP) or in `.videoqc.json`. Default: `youtube`.

## Loudness and spec

| Preset ID | Name | Integrated loudness | Tolerance | True-peak ceiling | Sample rate | Color range |
|---|---|---|---|---|---|---|
| `youtube` | YouTube / Social | -14 LUFS | ±2 LU | -1 dBTP | 48000 Hz | not checked |
| `client_review` | Client Review / Agency Cut | -16 LUFS | ±4 LU | -1 dBTP | 48000 Hz | not checked |
| `broadcast_r128` | Broadcast EBU R128 | -23 LUFS | ±0.5 LU | -1 dBTP | 48000 Hz | `tv` (limited) |
| `broadcast_a85` | Broadcast ATSC A/85 | -24 LKFS | ±2 LU | -2 dBTP | 48000 Hz | `tv` (limited) |
| `screencast` | Slides / Screencast | -14 LUFS | ±3 LU | -1 dBTP | 48000 Hz | not checked |

App button labels: YouTube, Client Review, EBU R128, ATSC A/85, Slides. Presets never require pixel format or resolution; set those in [`.videoqc.json`](/docs/reference/config-file/).

## Timing thresholds

Seconds.

| Preset ID | Head/tail grace | Black tail warning | Min freeze | End-card grace | Min silence | Min dead channel | Min phase | Letterbox crop |
|---|---|---|---|---|---|---|---|---|
| `youtube` | 2.5 | 4.0 | 1.5 | 10.0 | 2.0 | 1.5 | 1.0 | on |
| `client_review` | 3.0 | 4.0 | 2.0 | none | 2.0 | 1.5 | 1.0 | on |
| `broadcast_r128` | 1.0 | 2.0 | 1.5 | none | 2.0 | 1.5 | 1.0 | on |
| `broadcast_a85` | 1.0 | 2.0 | 1.5 | none | 2.0 | 1.5 | 1.0 | on |
| `screencast` | 2.5 | 4.0 | 1.5 | none | 2.5 | 1.5 | 1.0 | off |

| Column | Config field | Effect |
|---|---|---|
| Head/tail grace | `ignore_head_tail_sec` | Black (and silence) at the very start or end up to this length is a normal fade and is suppressed |
| Black tail warning | none | A black tail at least this long is reported as `black_gap` |
| Min freeze | none | Shortest freeze that is reported |
| End-card grace | none | A freeze reaching the end that starts within this many seconds of the end is `info`, not a warning |
| Min silence | none | Shortest full silence that is reported |
| Min dead channel | none | Shortest one-sided silence that is reported |
| Min phase | none | Shortest phase inversion that is reported |
| Letterbox crop | `auto_crop_letterbox` | Detects black bars and checks only the active picture |

`screencast` turns `freeze_frame` off; all other checks keep the defaults on [All checks](/docs/checks/).

## The `custom` preset

Accepted in `.videoqc.json` and MCP `qc_scan_file`, not CLI `--preset`. Starts from `youtube` thresholds, to be overridden field by field in `.videoqc.json`.

## Overriding a preset

Resolution order:

1. **Base preset**: `--preset` (CLI) or `preset` (MCP); else `preset` in `.videoqc.json`; else `youtube`.
2. **Project config**: `audio.*`, `video.*`, `ignore_head_tail_sec`, `auto_crop_letterbox`, `rules` and `ignore_ranges` in `.videoqc.json` replace the base values, even when the preset came from the CLI.
3. **Grace override**: `--ignore-head-tail` (CLI) or `ignore_head_tail_sec` (MCP) applies last.

Example: EBU R128 timing with a -24 LUFS ±1 LU target:

```json
{
  "preset": "broadcast_r128",
  "audio": { "target_lufs": -24.0, "lufs_tolerance": 1.0 }
}
```

## Listing presets

`lastlooks presets --json`, or MCP `qc_list_presets` (which also returns every check code with label and description).
