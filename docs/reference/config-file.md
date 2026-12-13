---
title: "Config file (.videoqc.json)"
description: "Every .videoqc.json field with type, allowed values and effect."
url: https://lastlooks.ca/docs/reference/config-file/
markdown_url: https://lastlooks.ca/docs/reference/config-file.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Config file (.videoqc.json)

> Every .videoqc.json field with type, allowed values and effect.

`.videoqc.json` overrides a preset for every scan in a folder. All fields are optional; unknown fields are rejected by the schema, `schemas/videoqc-config.schema.json`. Recipes: [Project config](/docs/workflows/project-config/).

## Top-level fields

| Field | Type | Allowed values | Effect |
|---|---|---|---|
| `$schema` | string | any | Ignored by the engine; lets editors validate the file |
| `$comment` | string | any | Ignored |
| `preset` | string | `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast`, `custom` | Base preset when the CLI or MCP call gives none. The desktop app always uses the target you pick |
| `start_timecode` | string or null | `HH:MM:SS:FF` or `HH:MM:SS;FF` (hours 00–23) | Timeline start for files with **no** embedded timecode. Skipped if it does not suit the file's frame rate |
| `ignore_head_tail_sec` | number | ≥ 0 | Head/tail grace for black and silence. CLI `--ignore-head-tail` and MCP `ignore_head_tail_sec` override it |
| `auto_crop_letterbox` | boolean | | Detect black bars and check only the active picture |
| `video` | object | see below | Video spec requirements |
| `audio` | object | see below | Loudness and audio spec |
| `rules` | object | see below | Severity per check |
| `ignore_ranges` | array | see below | Time ranges where findings are suppressed |

## `video`

| Field | Type | Allowed values | Effect |
|---|---|---|---|
| `required_color_range` | string or null | `tv`, `pc`, `null` | Flag a different color range tag. Files tagged `unknown` are not flagged |
| `required_pix_fmt` | string or null | FFmpeg pixel format name, for example `yuv422p10le` | Flag a different pixel format |
| `required_resolution` | string or null | `WIDTHxHEIGHT`, for example `3840x2160` | Flag a different resolution |

`null` means "use the preset's value", not "off". To stop spec checks, set `"delivery_spec_violation": "off"` in `rules`.

## `audio`

| Field | Type | Allowed values | Effect |
|---|---|---|---|
| `target_lufs` | number | | Integrated loudness target |
| `lufs_tolerance` | number | ≥ 0 | Allowed distance from the target, in LU |
| `max_true_peak_dbtp` | number | | True-peak ceiling |
| `required_sample_rate` | integer or null | ≥ 0, for example `48000` | Required audio sample rate. `null` keeps the preset's value (48000 Hz) |

## `rules`

Issue code → severity (`error`, `warning`, `info`, `off`; `off` removes the finding). Unlisted codes keep their default.

| Key | Default |
|---|---|
| `vfr_detected` | `error` |
| `stream_duration_mismatch` | `warning` |
| `delivery_spec_violation` | `warning` |
| `flash_frame_black` | `error` |
| `black_gap` | `warning` |
| `freeze_frame` | `warning` (`off` for `screencast`) |
| `silence_gap` | `warning` |
| `dead_audio_channel` | `error` |
| `loudness_out_of_range` | `warning` |
| `true_peak_exceeded` | `error` |
| `phase_cancellation` | `warning` |

## `ignore_ranges[]`

| Field | Type | Required | Format |
|---|---|---|---|
| `start_tc` | string | yes | `HH:MM:SS:FF` or `HH:MM:SS;FF` |
| `end_tc` | string | yes | Same |
| `reason` | string | no | Shown as the suppression reason |

A candidate is suppressed only if completely inside a range. Ranges apply to black, freeze, silence, dead-channel and phase candidates, not file-level findings, and are read in the timeline's drop-frame mode whatever separator you type.

## Minimal example

```json
{
  "$schema": "./videoqc-config.schema.json",
  "preset": "client_review",
  "rules": { "phase_cancellation": "error" }
}
```

## Full example

The example shipped in the repository (`schemas/videoqc-config.example.json`):

```json
{
  "$schema": "./videoqc-config.schema.json",
  "preset": "youtube",
  "start_timecode": null,
  "ignore_head_tail_sec": 2.5,
  "auto_crop_letterbox": true,
  "video": {
    "required_color_range": null,
    "required_pix_fmt": null,
    "required_resolution": null
  },
  "audio": {
    "target_lufs": -14.0,
    "lufs_tolerance": 2.0,
    "max_true_peak_dbtp": -1.0,
    "required_sample_rate": 48000
  },
  "rules": {
    "vfr_detected": "error",
    "stream_duration_mismatch": "warning",
    "delivery_spec_violation": "warning",
    "flash_frame_black": "error",
    "black_gap": "warning",
    "freeze_frame": "warning",
    "silence_gap": "warning",
    "dead_audio_channel": "error",
    "loudness_out_of_range": "warning",
    "true_peak_exceeded": "error",
    "phase_cancellation": "warning"
  },
  "ignore_ranges": [
    {
      "start_tc": "00:00:00:00",
      "end_tc": "00:00:05:00",
      "reason": "Client intro slate and countdown bars"
    }
  ]
}
```
