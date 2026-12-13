---
title: "Compare versions and end-card check"
description: "See exactly what changed between two versions of an export, with timecodes and allow rules, and check an end card or logo against the approved image."
url: https://lastlooks.ca/docs/workflows/compare-versions/
markdown_url: https://lastlooks.ca/docs/workflows/compare-versions.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Compare versions and end-card check

> See exactly what changed between two versions of an export, with timecodes and allow rules, and check an end card or logo against the approved image.

`lastlooks diff` compares two versions of an export and lists what changed (picture, audio, timing or export settings) with timecodes. Say what was allowed to change, such as "only the last 3 seconds" or "audio must be identical", and everything else is flagged. `--reference` checks an end card or logo against an approved image. Available since 0.1.0-alpha.6 from the CLI and through an AI assistant; an app screen comes in the next release.

## Compare two versions

The client approved `Spot_30s_EN_16x9_v2.mov` and asked only for a new end card. Compare v3 with v2, allowing changes in the last 3 seconds and requiring identical audio:

```bash
lastlooks diff Spot_30s_EN_16x9_v2.mov Spot_30s_EN_16x9_v3.mov \
  --allow-region last:3s --audio identical
```

| Change type | What counts |
|---|---|
| Picture | Frames that differ beyond re-encode noise |
| Audio | Audio that differs, compared through the same frame alignment |
| Timing | Inserted or removed frames, reported once at the edit point (not "everything after changed") |
| Spec | Resolution, frame rate, codec, channels and so on; by default only bitrate may change |

Each change has timecodes in the new file and is marked expected or unexpected.

| Allow rule | Meaning |
|---|---|
| `--allow-region last:3s`, `first:2s` | Changes expected in the last 3 s or first 2 s |
| `--allow-region 01:00:27:00-01:00:30:00` | Timeline timecode, including the start timecode |
| `--allow-region 12.5-15s` | Seconds from the head |
| `--picture`, `--audio`, `--timing`, `--spec` `identical` | No change of this kind allowed anywhere |
| `--picture`, `--audio`, `--timing`, `--spec` `any` | Any change of this kind is fine |

Exit code `0` when there are no unexpected changes, `1` otherwise, `2` on a runtime error. `--frame-step 2` analyzes every 2nd frame for a faster, coarser pass.

## End-card and logo check

```bash
lastlooks diff Spot_30s_EN_16x9_v2.mov Spot_30s_EN_16x9_v3.mov \
  --allow-region last:3s --reference approved_endcard.png
```

| Flag | Default | Meaning |
|---|---|---|
| `--reference` | none | The approved image (PNG or JPEG) |
| `--at` | `last` | Where to look: `last` or `first` (best non-black frame of the last or first 3 s, so an end card followed by black still matches), a timecode, seconds, or `START-END` |
| `--region` | whole frame | Only part of the frame, as `x,y,w,h` fractions, for example `0.7,0.8,0.3,0.2` for a logo in the lower right |
| `--threshold` | `0.8` | Minimum score (0 to 1) to count as a match |

The result gives the score and the matched timecode. A full-range still exported from the video still matches the video frame.

## With an AI assistant

| Tool | Purpose |
|---|---|
| `qc_compare_versions` | `old`, `new`, `allow` rules, and `picture`/`audio`/`timing`/`spec` set to `identical`, `any` or `regions` |
| `qc_match_reference` | `path`, `reference`, `at`, `region`, `threshold` |

The `compare-versions` workflow turns the client's notes into allow rules, runs the diff and looks only at unexpected changes. With a baseline version, `qc_keyframes` offers only changed shots for a content check. Setup: [MCP server](/docs/ai/mcp-server/).

## In the app (next release)

The **Compare** screen takes the old and new export (picked with a file dialog) and your allow rules, then shows a timeline of expected and unexpected changes with before/after frames. It exports markers (EDL or CSV) and a CSV of changes, and checks the end card against an approved image. See the [Changelog](/changelog/).

All flags: [CLI reference](/docs/reference/cli/#lastlooks-diff).
