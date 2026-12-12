---
title: "Files without timecode"
description: "Why marker export needs a confirmed start timecode, and four ways to set it."
url: https://lastlooks.ca/docs/workflows/files-without-timecode/
markdown_url: https://lastlooks.ca/docs/workflows/files-without-timecode.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Files without timecode

> Why marker export needs a confirmed start timecode, and four ways to set it.

Files with no embedded timecode (common with `.mp4`) are still scanned, but markers are not written until you confirm the start timecode: a wrong guess puts every marker on the wrong frame.

## How to tell

| Surface | Sign |
|---|---|
| Desktop app | The header says "This start isn't confirmed. Set it when you export." The export window asks for the start timecode |
| CLI report | `Start TC: 00:00:00;00 (assumed: no timecode in file)` |
| JSON / MCP | `file.timecode_source` is `"assumed"` and `file.embedded_timecode` is `null` |

The assumed start is `00:00:00:00`, drop-frame at 29.97 or 59.94 fps; report timecodes use it.

## Timecode format

| You type | Meaning |
|---|---|
| `01:00:00:00` | Non-drop-frame (NDF) |
| `01:00:00;00` | Drop-frame (DF), 29.97 and 59.94 fps only |

Errors: `;` at a rate with no drop-frame (for example 25 or 30 fps), or a label drop-frame skips (for example `00:01:00;00`).

## Four ways to set it

### 1. Desktop app

Press **E**, type the timeline's start timecode, click **Use this timecode**. Markers update without a rescan, unless the scan used `ignore_ranges`: then LastLooks rescans (ranges are in timecode) and clears that file's dismissals (finding IDs can change).

### 2. CLI

```bash
lastlooks scan ./Spot_30s_EN_16x9_v3.mp4 --start-tc '01:00:00:00' \
  --export-markers ./markers.edl
```

Quote values containing `;` so the shell does not end the command. `--start-tc` also works with `lastlooks inspect --tc`.

### 3. MCP

Pass `start_timecode` to `qc_scan_file`, `qc_export_markers` or `qc_inspect_timestamp`. `qc_export_markers` applies it to an existing report without a rescan:

```json
{
  "report_path": "/Users/me/QC/Spot_30s_EN_16x9_v3.qc.json",
  "start_timecode": "01:00:00:00",
  "output_path": "/Users/me/QC/Spot_30s_EN_16x9_v3_markers.edl",
  "format": "resolve_edl"
}
```

Agents must ask the user for the start and drop-frame mode, never guess.

### 4. Project config

A `start_timecode` in `.videoqc.json` covers a whole folder:

```json
{
  "start_timecode": "01:00:00:00"
}
```

Used only for files without embedded timecode, never replacing it. Skipped if it does not suit the frame rate (for example `;` at 25 fps), leaving the start unconfirmed.

## Priority

| Order | Source | `timecode_source` |
|---|---|---|
| 1 | `--start-tc`, `start_timecode` argument, or the app's export window | `user_set` |
| 2 | Timecode embedded in the file (video stream tag, then timecode track, then container tag) | `embedded` |
| 3 | `start_timecode` in `.videoqc.json` | `config` |
| 4 | Nothing set | `assumed` (marker export blocked) |

## Changing the start after a scan

Reports keep frame numbers, so a new start re-labels timecodes without re-analysis. Exception: with `ignore_ranges`, a new start changes what was ignored, so rescan.
