---
title: "How a scan works"
description: "Scan stages, audio layouts, confidence, ordering, marker colors and determinism."
url: https://lastlooks.ca/docs/checks/how-scans-work/
markdown_url: https://lastlooks.ca/docs/checks/how-scans-work.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# How a scan works

> Scan stages, audio layouts, confidence, ordering, marker colors and determinism.

A scan probes the file, runs one FFmpeg filter pass, then a rules engine turns detections into findings, suppresses normal edits such as fades, and assigns severity and timecode. Same file and settings, same findings.

## Stages

| Stage | What happens |
|---|---|
| 1. Probe | `ffprobe` reads container, codec, pixel format, resolution, frame rate, audio layout, color range and embedded timecode. If letterbox crop is on, 5 sample frames are read to find black bars |
| 2. Signal scan | One FFmpeg pass with `blackdetect`, `freezedetect`, `vfrdet` on video and `silencedetect`, `loudnorm`, `aphasemeter` on audio |
| 3. Rules engine | Merges and classifies detections, applies the preset and `.videoqc.json`, suppresses expected events, sets severity, confidence, timecode and marker color |
| 4. On request | Contact sheets (`inspect`, `qc_inspect_timestamp`), ±2s preview loops (desktop app), marker files |

Only LGPL FFmpeg filters are used; the app bundles its own FFmpeg and FFprobe.

## Audio layouts

Audio checks depend on `file.audio_topology`:

| Layout | Silence | Loudness and true peak | Dead channel | Phase |
|---|---|---|---|---|
| `none` | no | no (`audio_metrics` is `null`) | no | no |
| `mono` | yes | yes | no | no |
| `stereo` | yes | yes | yes | yes |
| `dual_mono` (two mono streams) | yes | yes | yes | yes |
| `multichannel` | yes | yes | no | first two channels |

No audio stream gives a `stream_duration_mismatch` finding unless that rule is off.

## Confidence

Fixed per kind of finding (0 to 1), reflecting how often it is a real mistake:

| Finding | Confidence |
|---|---|
| `delivery_spec_violation` | 0.92 to 0.99 depending on the field |
| `true_peak_exceeded` | 0.98 |
| `flash_frame_black`, `vfr_detected`, `loudness_out_of_range` | 0.96 |
| `dead_audio_channel` | 0.94 |
| `stream_duration_mismatch` | 0.90 (no audio) or 0.93 (length differs) |
| `phase_cancellation` | 0.88 |
| `black_gap` | 0.85 (long tail) or 0.65 (mid-timeline) |
| `silence_gap` | 0.78 |
| `freeze_frame` | 0.70, or 0.50 for a likely end card |

Look at the 0.65 to 0.70 findings before acting (fades and title cards can be intentional) with the app's 3-frame strip, `lastlooks inspect` or `qc_inspect_timestamp`.

## Ordering and IDs

Sorted by severity (error, warning, info), then start time (file-level first), then code. IDs (`iss_001`, `iss_002`, ...) are assigned after sorting: stable for the same inputs, changed if findings change.

## Marker colors

| Severity | Codes | Color |
|---|---|---|
| error | any | Red |
| warning | `phase_cancellation`, `silence_gap` | Purple |
| warning | all others | Yellow |
| info | any | Blue |

## Determinism

- No randomness, no network. Same file, preset, `.videoqc.json`, flags and `rules_version` give the same findings, IDs, timecodes and metrics.
- Only `summary.scan_time_ms` varies; `file.path` is the path you passed.
- `rules_version` (now `2026.11`) changes with detection rules; `schema_version` (now `1.1.0`) with the JSON shape. Compare reports only when both match.
