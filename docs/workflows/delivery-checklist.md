---
title: "Delivery checklist and client profiles"
description: "Planned reconciliation of a folder of exports against required deliverables and a client profile."
url: https://lastlooks.ca/docs/workflows/delivery-checklist/
markdown_url: https://lastlooks.ca/docs/workflows/delivery-checklist.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Delivery checklist and client profiles

> Planned reconciliation of a folder of exports against required deliverables and a client profile.

:::caution[Preview]
In development, not in the current beta; details may change. `lastlooks manifest` prints `not implemented yet` and exits `2`.
:::

The delivery checklist (F2) will compare a folder of exports with the files you owe and report missing, unexpected and wrong-spec files, plus normal QC per file. Client profiles (F3) will store a client's delivery rules.

## Planned inputs

One saved, human-reviewable checklist format (JSON), built from:

| Input | Example |
|---|---|
| A spreadsheet exported as CSV | Column names do not have to match an exact template |
| Shorthand | `EN,FR x 15s,30s x 9:16,16:9`: languages × durations × aspect ratios |
| Existing filenames | Infer the pattern from files already in the folder, such as `Spot_30s_EN_16x9_v3.mov` |

## Planned report

| Result | Meaning |
|---|---|
| Missing | A required deliverable has no matching file |
| Unexpected | A file matches no deliverable |
| Wrong spec | Duration, aspect ratio, resolution, frame rate or loudness differs from the deliverable |
| Technical QC | The normal per-file findings from [All checks](/docs/checks/) |

## Planned client profiles

- Delivery spec (checked by the engine).
- Filename template.
- Required and forbidden on-screen text (checked by your assistant via [LastLooks AI](/docs/ai/), not the engine).
- Reference images, such as an approved end card or logo.
- The approved script.

## Planned surfaces

| Surface | Name | Status |
|---|---|---|
| CLI | `lastlooks manifest`: reconcile a folder against a delivery manifest (CSV) and client profile | Placeholder subcommand; flags not defined yet |
| MCP | `qc_checklist_from_table`: checklist JSON from CSV, shorthand or folder inference | Planned |
| MCP | `qc_check_delivery`: reconciliation report for a folder and checklist (and profile) | Planned |
| Desktop app | Checklist view | Planned |

With LastLooks AI, your assistant turns a free-form request ("check this folder against the client's email") into a checklist once and shows it to you; the engine then checks every file with no further model calls.
