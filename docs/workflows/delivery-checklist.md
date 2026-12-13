---
title: "Delivery checklist and client profiles"
description: "Check a folder of exports against what the client asked for (missing, unexpected, misnamed and wrong-spec files) and save a client's delivery rules once."
url: https://lastlooks.ca/docs/workflows/delivery-checklist/
markdown_url: https://lastlooks.ca/docs/workflows/delivery-checklist.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# Delivery checklist and client profiles

> Check a folder of exports against what the client asked for (missing, unexpected, misnamed and wrong-spec files) and save a client's delivery rules once.

A delivery checklist lists the files you owe. `lastlooks manifest` compares a folder with it and reports missing, unexpected and misnamed files, and exports with the wrong duration, size, aspect ratio, frame rate or loudness. A client profile stores a client's rules once for every project. Available since 0.1.0-alpha.6 from the CLI and through an AI assistant; app screens come in the next release.

## Start a checklist

| Start from | CLI | Example |
|---|---|---|
| A deliverables spreadsheet, exported as CSV or TSV | `--checklist deliverables.csv` | Column names do not have to match a template; unknown columns become tags |
| A one-line shorthand in a `.txt` file | `--checklist spot.txt` | `Spot_{lang}_{dur}_{ar} : lang=EN,FR x dur=15s,30s x ar=9:16,16:9` |
| The files already in the folder | `--infer` | Finds the parts of the names that vary (such as `Spot_30s_EN_16x9_v3.mov`) and proposes every combination, so gaps show up |
| A checklist JSON | `--checklist checklist.json` | Schema: [`delivery-checklist.schema.json`](https://lastlooks.ca/schemas/delivery-checklist.schema.json) |

`--write-checklist checklist.json` saves any of these as JSON to review, edit and reuse.

### Shorthand

```text
Spot_{lang}_{dur}_{ar} : lang=EN,FR x dur=15s,30s x ar=9:16,16:9
```

- `TEMPLATE : DIMENSIONS`. Each dimension is `key=value1,value2`, separated by ` x `; every combination becomes a deliverable (8 here).
- Keys with meaning: `lang`, `dur`, `ar`, `res` (`1080x1920`), `fps`, `lufs`. Other keys become tags.
- In filenames `9:16` is written `9x16`. Without an extension the template matches any extension.
- One definition per line; lines starting with `#` are ignored. Without `TEMPLATE :` the name is the values joined with `_`.

With an AI assistant you do not need the syntax: paste the brief or the client's email and it writes the checklist, shows it to you, then runs the check.

## Check the folder

```bash
lastlooks manifest ~/Deliveries/Spot --checklist spot.txt --qc --preset youtube
```

| Result | Meaning |
|---|---|
| Missing | A deliverable has no matching file |
| Near match | A file looks like a deliverable but is misnamed (case or separators differ) |
| Unexpected | A file matches no deliverable |
| Mismatched | Duration, resolution, aspect ratio, frame rate or loudness differs from the deliverable |
| Technical QC | With `--qc`: the normal per-file findings from [All checks](/docs/checks/) |

Exit code `0` when nothing is missing, misnamed, mismatched or failing QC, `1` otherwise, `2` on a runtime error. `--json` prints the report as JSON.

## Client profiles

A client profile is a JSON file with what stays the same across a client's jobs. Pass it with `--profile client.json`, or set `"profile"` in the checklist.

| Field | Checked by |
|---|---|
| `delivery`: `fps`, `width`, `height`, `lufs`, `lufs_tol`, `max_true_peak` | The engine, as defaults for every deliverable (values on a deliverable win) |
| `filename_template`, for example `Spot_{lang}_{dur}_{ar}` | The engine, for deliverables without a filename or pattern |
| `required_text`, `forbidden_text` | Your AI assistant ([LastLooks AI](/docs/ai/)) |
| `references`: approved end cards and logos (`id`, `image`, optional `region` and `at`) | The engine via `qc_match_reference`, run by your assistant |
| `approved_script`, `notes` | Your AI assistant |

Relative paths in a profile are resolved against the profile's folder. With an assistant that supports MCP prompts, the `setup-client-profile` workflow interviews you and writes the file.

## With an AI assistant

| Tool | Purpose |
|---|---|
| `qc_checklist_from_table` | Checklist JSON from a CSV (`path`), shorthand (`text`) or existing filenames (`folder`) |
| `qc_check_delivery` | Folder against a checklist (and `profile`), with `qc: true` for technical QC |

The `check-delivery` workflow does this end to end. Setup: [MCP server](/docs/ai/mcp-server/).

## In the app (next release)

- **Delivery**: build a checklist from a CSV, a shorthand pattern or the folder's files, optionally with a client profile, and edit it before checking. Results list missing, unexpected, wrong-spec, misnamed and QC-failing files, with a CSV export. Spreadsheets must be CSV (not XLSX); codec and container are not checked.
- **Profiles**: create and edit client profiles. They are the same files the CLI and your assistant use.

See the [Changelog](/changelog/).

All flags: [CLI reference](/docs/reference/cli/#lastlooks-manifest).
