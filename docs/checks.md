---
title: "All checks"
description: "Every LastLooks check with its issue code, severity, thresholds and false-positive controls."
url: https://lastlooks.ca/docs/checks/
markdown_url: https://lastlooks.ca/docs/checks.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# All checks

> Every LastLooks check with its issue code, severity, thresholds and false-positive controls.

LastLooks runs 11 deterministic checks per scan. Each finding has an issue code (used in JSON, `.videoqc.json` and MCP), a severity (`error`, `warning`, `info`) and a scope: `file` (whole file) or `interval` (start and end timecode). Only interval findings become markers.

## Check table

| Code | Label | Default severity | Scope | What it detects |
|---|---|---|---|---|
| `flash_frame_black` | Flash Black Frame | error | interval | 1 to 3 black frames in the middle of the timeline |
| `black_gap` | Black Video Gap | warning | interval | 4 or more black frames mid-timeline, or a long black tail at the end |
| `freeze_frame` | Frozen Video Frame | warning (off for `screencast`) | interval | Picture does not change while time advances |
| `silence_gap` | Audio Silence Gap | warning | interval | All audio channels silent mid-timeline |
| `dead_audio_channel` | Dead Audio Channel | error | interval | One stereo channel silent while the other carries audio |
| `phase_cancellation` | Stereo Phase Cancellation | warning | interval | Left and right channels inverted against each other |
| `loudness_out_of_range` | Loudness Off Target | warning | file | Integrated loudness outside target ± tolerance |
| `true_peak_exceeded` | Audio True-Peak Clipping | error | file | True peak above the target's ceiling |
| `vfr_detected` | Variable Frame Rate (VFR) | error | file | The export has a variable frame rate |
| `stream_duration_mismatch` | Audio/Video Duration Mismatch | warning | file | No audio stream, or audio and video lengths differ |
| `delivery_spec_violation` | Delivery Spec Mismatch | warning | file | Sample rate, color range, pixel format or resolution differs from the target |

Change a severity or turn a check off with `rules` in [`.videoqc.json`](/docs/workflows/project-config/).

## Verdict

| Verdict | Rule | CLI exit code |
|---|---|---|
| `pass` | No errors and no warnings | 0 |
| `warn` | At least one warning, no errors | 0 |
| `fail` | At least one error | 1 |

Info findings never change the verdict. A scan that cannot run (missing file, corrupt media, FFmpeg not found) exits `2`.

## Black frames: `flash_frame_black` and `black_gap`

A frame is black when at least 98% of its pixels are below the threshold (FFmpeg `blackdetect`, `pic_th=0.98`, `pix_th=0.06`). Runs 0.35 s or less apart are merged, so a strobe gives one finding.

| Where the black run is | Length | Result |
|---|---|---|
| Starts at the very beginning | up to the head/tail grace (`ignore_head_tail_sec`) | Suppressed: normal fade in |
| Starts at the very beginning | longer than the grace | Treated like mid-timeline black (`black_gap`) |
| Ends at the very end | up to the grace | Suppressed: normal fade out |
| Ends at the very end | longer than the grace, shorter than the tail warning | Suppressed |
| Ends at the very end | at or above the tail warning (`tail_black_warn_sec`) | `black_gap`: "Long black tail" |
| Mid-timeline | 1 to 3 frames | `flash_frame_black` (confidence 0.96) |
| Mid-timeline | 4 frames or more | `black_gap` (confidence 0.65): may be an intentional fade |

A one-frame flash is almost always an unseen gap between clips. False positives:
- Letterbox/pillarbox bars are cropped away before checking (off for Slides / Screencast).
- Longer fades: raise the grace with `--ignore-head-tail <seconds>` or `ignore_head_tail_sec`.
- Intentional mid-timeline black (countdown, chapter break): add `ignore_ranges` or dismiss with **D**.

## Frozen frames: `freeze_frame`

Picture unchanged (FFmpeg `freezedetect`, noise `-60dB`) for at least the target's minimum (1.5 s; 2.0 s for Client Review). Confidence 0.70. Usually a render hang, offline clip or broken composition. False positives:
- A freeze at least 75% black is suppressed (the black check covers it).
- YouTube / Social: a freeze that runs to the end and starts within the last 10 s is `info` (confidence 0.50), a likely end screen.
- Slides / Screencast: `freeze_frame` is off.
- Title cards and holds: `ignore_ranges` or dismiss.

## Silence: `silence_gap`

All channels below -50 dB (FFmpeg `silencedetect`) for at least 2.0 s (2.5 s for Slides / Screencast). Confidence 0.78. Silence at the start or end within the head/tail grace is suppressed. Usually a muted dialogue track or missing music bed; cover intentional silence with `ignore_ranges` or dismiss.

## Dead channel: `dead_audio_channel`

Stereo or dual-mono only: one channel below -55 dB for at least 1.5 s while the other is active. Names the channel (`Left` or `Right`). Confidence 0.94. Both channels silent is left to `silence_gap`. Usually a mono mic panned to one side. Fix: dual mono or pan center.

## Phase inversion: `phase_cancellation`

FFmpeg `aphasemeter` reports the pair out of phase for at least 1.0 s (first two channels of multichannel audio). Confidence 0.88. Sounds hollow on headphones, cancels on phone speakers. Fix: invert one channel's polarity, or collapse to mono.

## Loudness and true peak: `loudness_out_of_range`, `true_peak_exceeded`

FFmpeg `loudnorm` measures integrated loudness (LUFS), loudness range (LU) and true peak (dBTP) over the whole file. Loudness is flagged when further from the target than the tolerance; true peak when above the ceiling. File-level, so never markers; values are in `audio_metrics`. Off-spec files get normalised or rejected; peaks above the ceiling can distort after encoding. Targets: [Delivery targets](/docs/checks/presets/).

## Variable frame rate: `vfr_detected`

Nominal and average frame rate differ by more than 0.5%, or FFmpeg `vfrdet` finds a spread of frame durations over 15%. Matroska timestamp rounding is ignored. Confidence 0.96. VFR (phones, screen recorders) drifts out of sync in editors. Fix: transcode to constant frame rate.

## Missing or truncated audio: `stream_duration_mismatch`

No audio stream, or audio and video lengths differ by more than 2 frames or 0.15 s, whichever is larger. For intentionally silent (MOS) exports set `"stream_duration_mismatch": "off"` in `.videoqc.json`.

## Spec mismatch: `delivery_spec_violation`

One finding per field that differs:

| Field | Checked when | Default |
|---|---|---|
| Audio sample rate | Always (every preset requires 48000 Hz) | 48000 Hz |
| Color range | The target requires one | `tv` for EBU R128 and ATSC A/85; not checked otherwise. A file tagged `unknown` is not flagged |
| Pixel format | Set in `.videoqc.json` (`video.required_pix_fmt`) | Not checked |
| Resolution | Set in `.videoqc.json` (`video.required_resolution`, for example `1920x1080`) | Not checked |

## Suppressed candidates

Filtered candidates are counted in `summary.suppressed_false_positives`. List them with `--include-suppressed` (CLI) or `include_suppressed: true` (MCP). The app shows them under **Hidden** as "Auto-filtered".

| Reason | Meaning |
|---|---|
| `head_grace_under_<n>s` | Black at the start, within the grace |
| `tail_grace_under_<n>s` | Black at the end, within the grace |
| `tail_black_below_warn_threshold` | Black tail longer than the grace but shorter than the tail warning |
| `freeze_overlaps_black_screen` | Freeze that is mostly black |
| `head_tail_silence_grace` | Short silence at the start or end |
| `both_channels_silent_handled_by_silence_gap` | Dead-channel candidate where both channels were silent |
| your `reason` text, or `ignore_range <start>-<end>` | Inside an `ignore_ranges` entry |
