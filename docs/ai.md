---
title: "LastLooks AI"
description: "Connect your own AI assistant to LastLooks to check what is in the picture and the script, with the exact facts still coming from the offline engine."
url: https://lastlooks.ca/docs/ai/
markdown_url: https://lastlooks.ca/docs/ai.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# LastLooks AI

> Connect your own AI assistant to LastLooks to check what is in the picture and the script, with the exact facts still coming from the offline engine.

LastLooks AI is your own AI assistant connected to the LastLooks [MCP server](/docs/ai/mcp-server/), which ships inside the app. The engine measures exact facts offline; your assistant adds judgement on content, such as a misspelled name in a lower third or a missing disclaimer. Available since 0.1.0-alpha.6.

It works with any assistant that supports local MCP servers. Checked: Claude Desktop, Claude Code, Cursor, VS Code, Codex CLI, Gemini CLI and LM Studio. **ChatGPT is not supported yet**: it connects only to remote MCP servers, and the LastLooks server is local.

## What it adds

| Found by | Examples |
|---|---|
| The engine | Black flashes, freezes, dead channels, phase, loudness, true peak, VFR, spec mismatches |
| The engine | Missing, unexpected or misnamed deliverables; wrong duration, size, aspect ratio, frame rate or loudness; changes between versions outside what was allowed; end card or logo not matching the approved image |
| Your assistant | Spelling mistakes, wrong names, prices, dates or language, missing disclaimers, placeholder graphics, watermarks, wrong or outdated logo, voice-over or subtitles not matching the approved script |

Your assistant's findings can be exported as purple "Content review" markers next to the technical markers (DaVinci Resolve EDL; Premiere CSV import not yet verified).

## Get started

1. In LastLooks, open the **Local AI** panel and copy the config.
2. Paste it into your assistant's MCP settings: [Connect your assistant](/docs/ai/mcp-server/#connect-your-assistant).
3. Ask, for example: `Check /Users/me/Deliveries/Spot against this brief: EN and FR, 15s and 30s, 9:16 and 16:9, -14 LUFS.`

Assistants that support MCP prompts also list five ready-made [workflows](/docs/ai/mcp-server/#workflows-mcp-prompts): check a delivery, compare versions, content check, set up a client profile, and fix and re-check. In Claude Code they also come as a plugin.

## The assistant judges, the engine decides

- The assistant turns a free-form request ("check this folder against the client's email") into a delivery checklist once and shows it to you before anything runs.
- The engine checks every file against it. Rescans cost no tokens; sign-off rests on a file and a checklist, not a model's opinion.
- Timecodes, durations, loudness, specs and verdicts always come from the engine.

## How it is tested

We run an AI assistant through the five workflows against a synthetic kit of exports with planted problems, and score what it catches, misses and flags wrongly. Results will be published once current fixes land.

## Privacy

- The LastLooks app never uploads anything, with or without an assistant.
- Frames go only to the assistant you connect. It sends tool results (JSON, and frames for visual checks) to its model provider under your plan and its terms.
- With a local model in LM Studio, everything stays on your machine. Visual checks need a local model with image input.
- LastLooks ships no LLM client, stores no API keys and bills no tokens.

## Token budget

The tools limit what they send:

1. Offline checks first; no vision tokens on signal problems.
2. One keyframe per shot plus the first and last frames (end cards); near-duplicate shots collapsed.
3. Frames likely to contain text ranked first.
4. Contact sheets: up to 12 frames per image, tiles 512 px wide or less, timecodes in a text legend, not burnt in.
5. With a baseline version, only changed shots.
6. The workflows read the text-only `qc_keyframes` list before requesting images.

## Not available yet

- Desktop app screens for watch folders, delivery checklists, client profiles and version compare: coming in the next release. Until then, use the CLI or your assistant.
- ChatGPT support (needs a remote MCP server).
