---
title: "FAQ"
description: "Short answers on LastLooks privacy, formats, accuracy, editors and pricing."
url: https://lastlooks.ca/docs/reference/faq/
markdown_url: https://lastlooks.ca/docs/reference/faq.md
site: LastLooks (https://lastlooks.ca/)
index: https://lastlooks.ca/llms.txt
---

# FAQ

> Short answers on LastLooks privacy, formats, accuracy, editors and pricing.

## Does LastLooks upload my video?

No. Local FFmpeg, no network calls, no account. See [privacy model](/docs/start/#privacy-model).

## What happens if I connect an AI assistant?

LastLooks still uploads nothing. Your assistant sends what the MCP tools return (JSON, and small JPEG contact sheets when it asks for frames) to its model provider under your plan; never the video file. With a local model in LM Studio, nothing leaves your machine. See [MCP server](/docs/ai/mcp-server/#privacy).

## Which AI assistants work with LastLooks?

Any assistant that supports local MCP servers. Checked: Claude Desktop, Claude Code, Cursor, VS Code, Codex CLI, Gemini CLI and LM Studio. See [Supported assistants](/docs/ai/mcp-server/#supported-assistants).

## Does it work with ChatGPT?

Not yet. ChatGPT connects only to remote MCP servers, and the LastLooks server runs locally on your computer.

## Which file types can I scan?

`.mov`, `.mp4`, `.mxf` and `.mkv`.

## Which editors can import the markers?

DaVinci Resolve via marker EDL (tested by hand in Resolve 21.2 free). A Premiere Pro CSV is also exported; Premiere import is not yet verified. See [Markers in DaVinci Resolve](/docs/workflows/markers-to-resolve/).

## Why does it refuse to export markers?

The file has no embedded timecode. Set the start once: [Files without timecode](/docs/workflows/files-without-timecode/).

## Why are loudness and true peak not on my timeline?

They are whole-file findings with no position; see the findings list and `audio_metrics`.

## It flagged my fade to black. Is that a bug?

Start/end fades within the head/tail grace are ignored. Mid-timeline black of 4+ frames is a `black_gap` warning (confidence 0.65) because it may be intentional: dismiss with **D**, add `ignore_ranges`, or raise the grace. See [black frames](/docs/checks/#black-frames-flash_frame_black-and-black_gap).

## My screen recording is flagged as frozen everywhere.

Use Slides / Screencast (`screencast`): it turns off freeze detection and letterbox cropping.

## Is the result the same every time?

Yes, for the same file, settings and `rules_version`; only scan time differs. See [determinism](/docs/checks/how-scans-work/#determinism).

## Does it need an internet connection?

Only to download the installer.

## Where is the CLI?

Inside the app: the `lastlooks` binary (CLI and MCP server) ships with it. See [Install](/docs/start/install/#the-lastlooks-cli-and-mcp-server).

## Can I use watch folders, checklists or version compare in the app?

Not yet: app screens for them come in the next release. They work today from the CLI and through an AI assistant. See [Workflows](/docs/workflows/).

## What changed in the latest version?

See the [Changelog](/changelog/).

## Is it free?

The public beta is free and needs no account.

## Why does Windows warn me when I open it?

Windows builds are not code-signed yet. Mac builds are signed and notarized. See [Install](/docs/start/install/) for the one-time approval.
