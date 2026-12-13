---
title: "Markers in DaVinci Resolve"
description: "Export a LastLooks marker EDL and import it onto a Resolve timeline on the right frames."
url: https://lastlooks.ca/docs/workflows/markers-to-resolve/
markdown_url: https://lastlooks.ca/docs/workflows/markers-to-resolve.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Markers in DaVinci Resolve

> Export a LastLooks marker EDL and import it onto a Resolve timeline on the right frames.

Export a Resolve EDL with the same start timecode and drop-frame mode as your timeline, then in Resolve right-click the timeline in the Media Pool and choose **Timelines > Import > Timeline Markers from EDL**. Tested by hand in Resolve 21.2 free: zero frames of offset.

## Before you export: match the start timecode

EDL timecodes are absolute, so LastLooks and Resolve must agree on:

| Setting | Example | Where LastLooks gets it |
|---|---|---|
| Timeline start timecode | `01:00:00:00` | Embedded in the file, or set by you (`--start-tc`, `start_timecode`, the app's export window, or `.videoqc.json`) |
| Drop-frame (DF) or non-drop-frame (NDF) | 29.97 fps DF | Embedded in the file, or the separator you type: `;` before the frames means DF, `:` means NDF |

Drop-frame exists only at 29.97 and 59.94 fps; 30 and 60 fps are always non-drop.

Check what LastLooks used:

- App: export window shows `Start TC: 01:00:00:00 NDF`; **Change** corrects it.
- CLI: header shows `Start TC: 01:00:00:00 (from file)` and `(NDF)` or `(DF)`.
- JSON: `file.start_timecode`, `file.drop_frame`, `file.timecode_source`.

No embedded timecode? See [Files without timecode](/docs/workflows/files-without-timecode/).

## Export the EDL

- **App:** press **E**, **DaVinci Resolve (.edl)** tab, **Save .edl**.
- **CLI:**

```bash
lastlooks scan ./Spot_30s_EN_16x9_v3.mov --preset youtube \
  --export-markers ./Spot_30s_EN_16x9_v3_markers.edl --marker-format resolve_edl
```

`--marker-min-severity warning` skips info markers; `error` keeps errors only.

## Import into Resolve 21.2

1. Open the timeline that was rendered to the scanned file.
2. In the **Media Pool**, right-click the timeline itself.
3. Choose **Timelines > Import > Timeline Markers from EDL**.
4. Select the `.edl` file.

Markers appear on the ruler, named with ID, label and message (for example `[iss_002] Flash Black Frame: 1-frame black flash at 01:00:12:04 ...`) and colored by severity (red error, yellow warning, purple for phase and silence warnings, blue info).

:::note
**File > Import** does not list this command; its EDL entries (such as pre-conformed EDL) import edits, not markers.
:::

Only interval findings are exported (file-level findings have no position), dismissed findings are skipped in the app, and every marker spans at least one frame. Format details: [Marker formats](/docs/reference/marker-formats/).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| All markers are off by the same large amount (for example an hour) | Start timecode differs from the Resolve timeline | Re-export with the timeline's start timecode |
| Markers drift further off later in the timeline (a few frames after 10 minutes) | DF and NDF are mixed up | Re-export with the other separator: `;` for DF, `:` for NDF |
| `No markers were exported` error | File has no embedded timecode and none was set | Set the start timecode; see [Files without timecode](/docs/workflows/files-without-timecode/) |
| Fewer markers than findings | File-level and dismissed findings are skipped by design | None needed |
