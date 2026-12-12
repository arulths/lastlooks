---
title: "Compare versions and reference matching"
description: "Planned version diff with timecodes, and reference matching for end cards and logos."
url: https://lastlooks.ca/docs/workflows/compare-versions/
markdown_url: https://lastlooks.ca/docs/workflows/compare-versions.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Compare versions and reference matching

> Planned version diff with timecodes, and reference matching for end cards and logos.

:::caution[Preview]
In development, not in the current beta; details may change. `lastlooks diff` prints `not implemented yet` and exits `2`.
:::

Version compare (F4) will list what changed between two exports, with timecodes, and check it against rules such as "only the last 3 seconds may change". Reference matching (F5) will check an end card or logo against an approved image.

## Planned version compare

| Aspect | Plan |
|---|---|
| Method | Align the two files, compare per-frame perceptual hashes (pHash) and audio fingerprints |
| Output | Changed segments with timecodes, labelled picture, audio, timing or spec |
| Allow rules | Constraints such as "only the last 3 s may change" or "audio identical"; the report says whether each rule passed (planned flag: `--allow`) |

Example: the client approved `Spot_30s_EN_16x9_v2.mov` and asked only for a new end card. Compare `v3` with `v2`, allowing changes only in the last 3 seconds; any other change is reported with its timecode.

## Planned reference matching

| Aspect | Plan |
|---|---|
| Input | An approved image (end card, logo) |
| Output | A match score and the frame that was compared |
| Surface | `lastlooks diff --reference` (planned), and checklist rules |

## Planned surfaces

| Surface | Name | Status |
|---|---|---|
| CLI | `lastlooks diff` | Placeholder subcommand; flags not defined yet |
| MCP | `qc_compare_versions`: changed segments between two files, with allow-rule results | Planned |
| MCP | `qc_match_reference`: match score and frame for a reference image | Planned |
| Desktop app | Diff view | Planned |
