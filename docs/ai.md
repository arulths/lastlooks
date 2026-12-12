---
title: "LastLooks AI"
description: "What the planned LastLooks AI plugins add, who decides what, and how privacy and tokens are handled."
url: https://lastlooks.ca/docs/ai/
markdown_url: https://lastlooks.ca/docs/ai.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# LastLooks AI

> What the planned LastLooks AI plugins add, who decides what, and how privacy and tokens are handled.

:::caution[Preview]
LastLooks AI is in development and not available yet; details may change. The [MCP server](/docs/ai/mcp-server/) it builds on is shipped.
:::

LastLooks AI is planned plugins for Claude (first), ChatGPT, Gemini and other assistants over the local `lastlooks mcp` server. Your assistant adds judgement (a misspelled name in a lower third) on top of the engine's checks. Only the thin plugin layer differs per app; any MCP-capable app can already use the shipped tools.

## What it adds

| Found by | Examples |
|---|---|
| The engine (LastLooks, shipped) | Black flashes, freezes, dead channels, phase, loudness, true peak, VFR, spec mismatches |
| The engine (Preview) | Missing or unexpected deliverables, wrong duration or aspect, unintended changes between versions, end card not matching the approved image |
| Your AI assistant (LastLooks AI, Preview) | Spelling mistakes, wrong names, prices or language, missing disclaimers, placeholder graphics, watermarks, wrong logo, script and voice-over mismatch |

## The assistant judges, the engine decides

- The assistant turns a free-form request ("check this folder against the client's email") into a saved checklist of deliverables and rules, once, and shows it to you first.
- The engine checks every file against it. Rescans cost no tokens; sign-off rests on a file and a checklist, not a model's opinion.
- Timecodes, durations, loudness, specs and verdicts always come from the engine.

## Privacy

- The binary makes no network calls, with or without a plugin.
- If you connect an assistant, tool output (JSON, and frames for visual checks) goes to that provider under your plan and its terms.
- LastLooks ships no LLM client, stores no API keys and bills no tokens.
- Unattended pipelines that call a model without you would need a built-in API client; not part of this build.

## Token budget

The tools limit what they send:

1. Offline checks first; no vision tokens on signal problems.
2. One keyframe per shot plus the last frame (end cards); near-duplicates collapsed (pHash distance 6 or less).
3. Frames likely to contain text ranked first (edge density).
4. Contact sheets: up to 12 frames per image, 512 px wide or less, timecodes in a text legend, not burnt in.
5. With a baseline version, only changed shots.
6. Compact JSON, short keys, findings only.
7. Skills read the text-only `qc_keyframes` list before requesting images.

## Planned pieces

| Piece | Feature | Status |
|---|---|---|
| Evidence for AI: shot keyframes, near-duplicate removal, text-likely ranking, labelled contact sheets, changed-shots-only, optional local transcript | F6 | Preview |
| New MCP tools (`qc_keyframes`, `qc_contact_sheet`, `qc_transcript`, and others) | F7 | Preview; see [planned tools](/docs/ai/mcp-server/#planned-tools) |
| Plugins and skills per AI app (Claude first; ChatGPT, Gemini and others planned) | F8 | Preview |
