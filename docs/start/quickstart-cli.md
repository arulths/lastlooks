---
title: "Quickstart: CLI"
description: "Scan, export markers, get JSON and inspect frames with the lastlooks CLI."
url: https://lastlooks.ca/docs/start/quickstart-cli/
markdown_url: https://lastlooks.ca/docs/start/quickstart-cli.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Quickstart: CLI

> Scan, export markers, get JSON and inspect frames with the lastlooks CLI.

`lastlooks scan <file> --preset <target>` checks an export; add `--export-markers <path>` for NLE markers and `--json` for machine output. Exit code: `0` pass/warn, `1` errors found, `2` scan failed. The binary ships inside the app: [Install](/docs/start/install/#the-lastlooks-cli-and-mcp-server). For whole folders, deliveries and versions see `watch`, `manifest` and `diff` in the [CLI reference](/docs/reference/cli/).

## Scan a file

```bash
lastlooks scan ./Spot_30s_EN_16x9_v3.mov --preset youtube
```

Presets: `youtube`, `client_review`, `broadcast_r128`, `broadcast_a85`, `screencast`. Without `--preset`: the `.videoqc.json` preset next to the file, else `youtube`.

Output (illustrative):

```text
[FAIL] Issues found — fix before delivery  (Spot_30s_EN_16x9_v3.mov)
100% Local Scan | Preset: youtube | Time: 6.42s | Suppressed false alarms: 2
Media: 1920x1080 @ 23.976fps (NDF) | Start TC: 01:00:00:00 (from file) | Duration: 30.03s | Audio: Stereo (48000 Hz)
Audio Levels: -13.2 LUFS (target -14.0 LUFS) | True Peak: -0.41 dBTP (max -1.0 dBTP)

Summary: 2 error(s), 0 warning(s), 0 info
------------------------------------------------------------------------
[ERROR] iss_001 | FILE-LEVEL   | Audio True-Peak Clipping
        Audio true peak hits -0.41 dBTP, exceeding the -1.0 dBTP ceiling (risk of clipping/distortion).
        Fix: Add a true-peak limiter on your master bus set to -1.0 dBTP.
[ERROR] iss_002 | 01:00:12:04 -> 01:00:12:05 | Flash Black Frame
        1-frame black flash at 01:00:12:04 — almost certainly an accidental timeline gap.
        Fix: Jump to this timecode in your NLE and close the gap between clips.
------------------------------------------------------------------------
```

## Export markers

```bash
lastlooks scan ./Spot_30s_EN_16x9_v3.mov --preset youtube \
  --export-markers ./Spot_30s_EN_16x9_v3_markers.edl --marker-format resolve_edl
```

- `--marker-format`: `resolve_edl` (default) or `premiere_csv` (Premiere import not yet verified).
- `--marker-min-severity warning` writes errors and warnings; `error` writes errors only.
- No embedded timecode: add `--start-tc`, or no markers are written and the exit code is `2`. Quote drop-frame values (`;`):

```bash
lastlooks scan ./Spot_30s_EN_16x9_v3.mp4 --start-tc '01:00:00;00' \
  --export-markers ./markers.edl
```

Next: [Markers in DaVinci Resolve](/docs/workflows/markers-to-resolve/).

## Get JSON

```bash
lastlooks scan ./Spot_30s_EN_16x9_v3.mov --preset broadcast_r128 --json > report.json
```

Matches `qc-scan-report.schema.json` ([Report JSON](/docs/reference/report-json/)). `--include-suppressed` adds filtered candidates with reasons.

## Inspect a frame

JPEG of the previous, flagged and next frame:

```bash
lastlooks inspect ./Spot_30s_EN_16x9_v3.mov --tc 01:00:12:04 --out ./check.jpg
lastlooks inspect ./Spot_30s_EN_16x9_v3.mov --sec 12.17 --out ./check.jpg
```

## List presets

```bash
lastlooks presets
lastlooks presets --json
```

## Scan a whole folder

```bash
lastlooks watch ./exports --once --preset client_review
```

Exits `1` if any file has errors. Without `--once` it keeps watching and scans each finished export: [Watch folders](/docs/workflows/watch-folders/).

## Use it in a script

```bash
#!/usr/bin/env bash
# Fail a delivery script when any export has errors.
for f in ./exports/*.mov; do
  lastlooks scan "$f" --preset client_review --json > "${f%.*}.qc.json"
  code=$?
  if [ "$code" -eq 1 ]; then echo "FAIL: $f"; fi
  if [ "$code" -eq 2 ]; then echo "SCAN ERROR: $f"; fi
done
```

All flags: [CLI reference](/docs/reference/cli/).
