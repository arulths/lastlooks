---
title: "Project config (.videoqc.json)"
description: "Recipes for per-folder presets, rule severities, ignore ranges and start timecode in .videoqc.json."
url: https://lastlooks.ca/docs/workflows/project-config/
markdown_url: https://lastlooks.ca/docs/workflows/project-config.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Project config (.videoqc.json)

> Recipes for per-folder presets, rule severities, ignore ranges and start timecode in .videoqc.json.

A `.videoqc.json` in the same folder as your exports gives every scan there the same preset, thresholds, severities, ignore ranges and start timecode. It is found automatically; the CLI also takes `--config <path>` and MCP `config_path`.

## Where LastLooks looks

1. `--config` (CLI) or `config_path` (MCP), if given.
2. Else `.videoqc.json` next to the video. Parent folders are not searched.

Unreadable or invalid JSON stops the scan with `Invalid configuration`. The desktop app uses the same file, but the target you pick always replaces `preset`.

## Recipes

### Broadcast delivery with a fixed raster

```json
{
  "preset": "broadcast_r128",
  "video": {
    "required_resolution": "1920x1080",
    "required_pix_fmt": "yuv422p10le"
  }
}
```

### Silent (MOS) exports

```json
{
  "rules": { "stream_duration_mismatch": "off" }
}
```

### Treat freezes as errors, phase as info

```json
{
  "rules": {
    "freeze_frame": "error",
    "phase_cancellation": "info"
  }
}
```

Rule values: `error`, `warning`, `info`, `off`; names are the codes on [All checks](/docs/checks/).

### Ignore a slate and countdown

```json
{
  "ignore_ranges": [
    { "start_tc": "00:59:50:00", "end_tc": "01:00:00:00", "reason": "Slate and countdown" }
  ]
}
```

Only findings entirely inside a range are ignored. Ranges are timeline timecode, so changing the start after a scan requires a rescan.

### Folder of MP4s with no embedded timecode

```json
{
  "start_timecode": "01:00:00:00"
}
```

Used only for files without embedded timecode ([Files without timecode](/docs/workflows/files-without-timecode/)).

Every field is optional. Full example and field reference: [Config file](/docs/reference/config-file/).
