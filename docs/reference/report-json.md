---
title: "Report JSON"
description: "Every field of the scan report from lastlooks scan --json and MCP qc_scan_file."
url: https://lastlooks.ca/docs/reference/report-json/
markdown_url: https://lastlooks.ca/docs/reference/report-json.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Report JSON

> Every field of the scan report from lastlooks scan --json and MCP qc_scan_file.

One JSON object per scan, from `lastlooks scan --json`, MCP `qc_scan_file` (`structuredContent`) or the app's JSON export. Schema: `schemas/qc-scan-report.schema.json` (JSON Schema draft 2020-12), `schema_version` `1.1.0`.

## Example

```json
{
  "schema_version": "1.1.0",
  "rules_version": "2026.11",
  "file": {
    "path": "/Users/me/Exports/Spot_30s_EN_16x9_v3.mov",
    "container": "mov,mp4,m4a,3gp,3g2,mj2",
    "video_codec": "prores",
    "pix_fmt": "yuv422p10le",
    "resolution": "1920x1080",
    "fps": "23.976",
    "drop_frame": false,
    "start_timecode": "01:00:00:00",
    "timecode_source": "embedded",
    "embedded_timecode": "01:00:00:00",
    "uses_ignore_ranges": false,
    "is_vfr": false,
    "duration_sec": 30.03,
    "audio_streams": 1,
    "audio_topology": "stereo",
    "audio_sample_rate": 48000,
    "audio_channels": 2,
    "color_range": "tv",
    "color_transfer": "bt709",
    "active_crop": null
  },
  "preset": "youtube",
  "verdict": "fail",
  "summary": {
    "error_count": 1,
    "warning_count": 0,
    "info_count": 0,
    "suppressed_false_positives": 2,
    "scan_time_ms": 6420
  },
  "audio_metrics": {
    "integrated_lufs": -14.3,
    "loudness_range_lu": 6.1,
    "true_peak_dbtp": -1.6,
    "target_lufs": -14.0,
    "max_true_peak_dbtp": -1.0
  },
  "issues": [
    {
      "id": "iss_001",
      "code": "flash_frame_black",
      "scope": "interval",
      "severity": "error",
      "confidence": 0.96,
      "start_sec": 12.179,
      "end_sec": 12.221,
      "duration_sec": 0.042,
      "start_frame": 292,
      "duration_frames": 1,
      "timecode_in": "01:00:12:04",
      "timecode_out": "01:00:12:05",
      "marker_color": "Red",
      "message": "1-frame black flash at 01:00:12:04 — almost certainly an accidental timeline gap.",
      "suggested_action": "Jump to this timecode in your NLE and close the gap between clips."
    }
  ]
}
```

Values are illustrative; `container`, `video_codec`, `pix_fmt`, `color_range` and `color_transfer` use FFprobe's names.

## Top level

| Field | Type | Description |
|---|---|---|
| `schema_version` | string | Version of this JSON shape, `MAJOR.MINOR.PATCH` |
| `rules_version` | string | Version of the detection rules, for example `2026.11` |
| `file` | object | File properties |
| `preset` | string | Preset used: `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast`, `custom` |
| `verdict` | string | `pass`, `warn` or `fail` |
| `summary` | object | Counts |
| `audio_metrics` | object or null | Loudness measurements; `null` when the file has no audio |
| `issues` | array | Findings, sorted errors first, then by start time |
| `suppressed_issues` | array | Only present with `--include-suppressed` / `include_suppressed: true` |

## `file`

| Field | Type | Description |
|---|---|---|
| `path` | string | The path that was scanned |
| `container` | string | Container format name |
| `video_codec` | string | Video codec name |
| `pix_fmt` | string | Pixel format, for example `yuv420p` |
| `resolution` | string | `WIDTHxHEIGHT` |
| `fps` | string | Frame rate, for example `23.976`, `29.97`, `25` |
| `drop_frame` | boolean | Timecodes in this report are drop-frame |
| `start_timecode` | string | Timeline start used for all timecodes |
| `timecode_source` | string | `embedded`, `config`, `user_set` or `assumed`. Markers cannot be exported while `assumed` |
| `embedded_timecode` | string or null | The file's own start timecode, even when overridden |
| `uses_ignore_ranges` | boolean | `true` if the scan used `ignore_ranges`; changing the start timecode then needs a rescan |
| `is_vfr` | boolean | Variable frame rate detected |
| `duration_sec` | number | Duration in seconds |
| `audio_streams` | integer | Number of audio streams |
| `audio_topology` | string | `none`, `mono`, `stereo`, `dual_mono`, `multichannel` |
| `audio_sample_rate` | integer or null | Hz |
| `audio_channels` | integer | Channel count |
| `color_range` | string or null | `tv`, `pc`, `unknown` or `null` |
| `color_transfer` | string or null | Transfer characteristic, for example `bt709` |
| `active_crop` | object or null | `{ width, height, x, y }` of the active picture when letterboxing was detected |

## `summary`

| Field | Type | Description |
|---|---|---|
| `error_count` | integer | Number of `error` findings |
| `warning_count` | integer | Number of `warning` findings |
| `info_count` | integer | Number of `info` findings |
| `suppressed_false_positives` | integer | Candidates filtered out by the rules engine (always counted, even when not listed) |
| `scan_time_ms` | integer | Wall-clock scan time; varies between runs |

## `audio_metrics`

| Field | Type | Description |
|---|---|---|
| `integrated_lufs` | number or null | Integrated loudness, LUFS |
| `loudness_range_lu` | number or null | Loudness range, LU |
| `true_peak_dbtp` | number or null | Maximum true peak, dBTP |
| `target_lufs` | number | Target used for this scan |
| `max_true_peak_dbtp` | number | Ceiling used for this scan |

## `issues[]`

| Field | Type | Description |
|---|---|---|
| `id` | string | `iss_001`, `iss_002`, ... in sorted order |
| `code` | string | Issue code; see [All checks](/docs/checks/) |
| `scope` | string | `file` (whole file, no timecode) or `interval` (has a time range) |
| `severity` | string | `error`, `warning` or `info` |
| `confidence` | number | 0 to 1, fixed per kind of finding |
| `start_sec`, `end_sec`, `duration_sec` | number or null | Position in seconds from the start of the file; `null` for file scope |
| `start_frame`, `duration_frames` | integer or null | Position in frames from the start of the file; used to re-label timecodes |
| `timecode_in`, `timecode_out` | string or null | SMPTE timecodes on the timeline; `timecode_out` is the first frame after the problem |
| `marker_color` | string | `Red`, `Yellow`, `Blue`, `Cyan`, `Green` or `Purple` |
| `message` | string | Plain-English description |
| `suggested_action` | string | How to fix it |
| `details` | object | Optional, per code (below) |

### `details` by code

| Code | Keys |
|---|---|
| `vfr_detected` | `r_frame_rate`, `avg_frame_rate`, `vfrdet_ratio` (if measured) |
| `stream_duration_mismatch` | `audio_streams` (no audio) or `video_duration_sec`, `audio_duration_sec`, `delta_sec` |
| `delivery_spec_violation` | `field` (`audio_sample_rate`, `color_range`, `pix_fmt`, `resolution`), `expected`, `actual` |
| `dead_audio_channel` | `channel` (0 or 1), `channel_name` (`Left` or `Right`) |
| `loudness_out_of_range` | `integrated_lufs`, `target_lufs`, `tolerance_lu` |
| `true_peak_exceeded` | `true_peak_dbtp`, `max_true_peak_dbtp` |

## `suppressed_issues[]`

| Field | Type | Description |
|---|---|---|
| `code` | string | The code the candidate would have had |
| `scope` | string | Always `interval` |
| `start_sec`, `end_sec` | number | Position in seconds |
| `timecode_in`, `timecode_out` | string | Timeline timecodes |
| `suppression_reason` | string | Why it was filtered; see [Suppressed candidates](/docs/checks/#suppressed-candidates) |
