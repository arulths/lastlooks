---
title: "Quickstart: desktop app"
description: "Scan a video in the desktop app, review findings with the keyboard, and export markers."
url: https://lastlooks.ca/docs/start/quickstart-app/
markdown_url: https://lastlooks.ca/docs/start/quickstart-app.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Quickstart: desktop app

> Scan a video in the desktop app, review findings with the keyboard, and export markers.

Pick a delivery target, drop an export on the window, review findings with the keyboard, press **E** to export markers.

## 1. Scan a file

1. Under **Delivery target**, pick where the video is going ([thresholds](/docs/checks/presets/)):

   | Button in the app | Preset | Use it for |
   |---|---|---|
   | YouTube | YouTube / Social (`youtube`) | Web and creator masters (-14 LUFS) |
   | Client Review | Client Review / Agency Cut (`client_review`) | Review copies with relaxed loudness (-16 LUFS) |
   | EBU R128 | Broadcast EBU R128 (`broadcast_r128`) | European broadcast (-23 LUFS) |
   | ATSC A/85 | Broadcast ATSC A/85 (`broadcast_a85`) | US broadcast (-24 LKFS) |
   | Slides | Slides / Screencast (`screencast`) | Decks and screen recordings; static slides are not flagged as frozen |

2. Drop a `.mov`, `.mp4`, `.mxf` or `.mkv` file on the window, or click **Choose Video File**.

Each scan is saved under **Recent sessions**.

## 2. Read the result

The header shows the verdict: **Pass** (no errors or warnings), **Warn** (warnings, no errors) or **Fail** (at least one error).

Findings tabs: **All**, **Fix** (errors), **Review** (warnings and info), **Hidden** (dismissed items, plus auto-filtered ones such as a head fade, with the reason). The timeline shows each finding; click a finding or pin to inspect it.

## 3. Check each finding

Interval findings offer **Loop clip (±2s)** (plays two seconds either side, with audio) and a **3-frame strip** (previous, flagged, next). File-wide findings such as loudness show measured values instead.

| Key | Action |
|---|---|
| Up / Down arrow | Previous / next finding |
| Space | Play or pause the ±2s loop |
| D | Dismiss the finding as intentional, or restore a dismissed one |
| C | Copy the finding's SMPTE timecode |
| E | Open the export window |
| Esc | Close the export window or the Local AI drawer |

## 4. Export markers

Press **E**:

| Tab | File | Notes |
|---|---|---|
| DaVinci Resolve (.edl) | `<name>_lastlooks.edl` | Tested by hand in Resolve 21.2 free |
| Premiere Pro (.csv) | `<name>_lastlooks.csv` | Premiere import not yet verified |
| JSON Report (.json) | `<name>_lastlooks.json` | The full report, active findings only |

Dismissed findings are never exported. File-wide findings (loudness, true peak, VFR, spec, missing audio) have no timeline position, so they are not markers.

The window shows the start it will use, for example `Start TC: 01:00:00:00 NDF`; click **Change** to set another. Files with no embedded timecode require one first ([Files without timecode](/docs/workflows/files-without-timecode/)).

Click **Save .edl** (or **Save .csv**, **Save .json**) or **Copy**, then see [Markers in DaVinci Resolve](/docs/workflows/markers-to-resolve/).
