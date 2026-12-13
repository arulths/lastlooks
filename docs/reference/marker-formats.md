---
title: "Marker formats"
description: "Exact layout of the Resolve marker EDL and Premiere marker CSV that LastLooks writes."
url: https://lastlooks.ca/docs/reference/marker-formats/
markdown_url: https://lastlooks.ca/docs/reference/marker-formats.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Marker formats

> Exact layout of the Resolve marker EDL and Premiere marker CSV that LastLooks writes.

LastLooks writes a CMX 3600-style marker EDL for DaVinci Resolve (`resolve_edl`, tested in Resolve 21.2 free) and a Premiere Pro CSV (`premiere_csv`).

## Which findings become markers

- Only `interval` findings; file-level ones (loudness, true peak, VFR, spec, missing audio) are skipped.
- Optional filters: minimum severity (`--marker-min-severity`, `min_severity`) and IDs (`issue_ids`, MCP only; the app passes the findings you have not dismissed).
- Refused when `file.timecode_source` is `assumed`: the message starts "This file has no embedded timecode..." and no file is written.

## Resolve EDL (`resolve_edl`)

Example (illustrative):

```text
TITLE: VQC Spot_30s_EN_16x9_v3
FCM: NON-DROP FRAME

001  001      V     C        01:00:12:04 01:00:12:05 01:00:12:04 01:00:12:05
 |C:ResolveColorRed |M:[iss_001] Flash Black Frame: 1-frame black flash at 01:00:12:04 — almost certainly an accidental timeline gap. |D:1

002  001      V     C        01:00:21:10 01:00:23:02 01:00:21:10 01:00:23:02
 |C:ResolveColorYellow |M:[iss_002] Frozen Video Frame: Video stays frozen for 1.7s — possible render hang, broken comp, or static title card. |D:40

```

| Part | Meaning |
|---|---|
| `TITLE:` | `VQC` plus the file name without extension |
| `FCM:` | `DROP FRAME` or `NON-DROP FRAME`, from `file.drop_frame` |
| Event line | Event number, reel `001`, track `V`, cut `C`, then in/out timecodes twice |
| `\|C:` | Resolve marker color: `ResolveColorRed`, `ResolveColorYellow`, `ResolveColorPurple`, `ResolveColorBlue` (also `Cyan`, `Green`) |
| `\|M:` | Marker name: `[id] Label: message`. Pipes and line breaks are replaced by spaces; trimmed to 140 characters |
| `\|D:` | Duration in frames, at least 1 (so Resolve accepts every event) |

Import steps: [Markers in DaVinci Resolve](/docs/workflows/markers-to-resolve/).

## Premiere CSV (`premiere_csv`)

:::caution
Importing this CSV into Premiere Pro has not been verified yet. Check the result on a copy of your sequence.
:::

Example (illustrative):

```text
Marker Name,Description,In,Out,Duration,Marker Type
[iss_001] Flash Black Frame,1-frame black flash at 01:00:12:04 — almost certainly an accidental timeline gap. — Jump to this timecode in your NLE and close the gap between clips.,01:00:12:04,01:00:12:05,00:00:00:01,Comment
```

| Column | Content |
|---|---|
| Marker Name | `[id] Label` |
| Description | `message — suggested_action` |
| In | `timecode_in` |
| Out | `timecode_out` (same as In if missing) |
| Duration | Duration as timecode, at least one frame |
| Marker Type | Always `Comment` |

Fields with commas, quotes or line breaks are double-quoted; inner quotes are doubled.

## Timecode rules

- Timecodes are absolute: `start_timecode` plus the frame position in the file.
- Drop-frame (`;` in input, `DROP FRAME` in the EDL) exists only at 29.97 and 59.94 fps; 30 and 60 fps are always non-drop.
- No embedded start: see [Files without timecode](/docs/workflows/files-without-timecode/).
