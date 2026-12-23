---
slug: martllm
name: Generate media for the quoted maximum cost
summary: Lists live model prices, quotes one image, video, music or speech request as a hard maximum cost, then runs it inside that cap.
description: >
  Official MartLLM skill: one OpenAI- and Anthropic-compatible API and MCP server over an open
  market of chat, image, video, music and speech models. The skill makes cost a step before the
  call: it lists models with the live price, quotes one concrete request as the hard maximum,
  shows that maximum, and only runs inside it, so an unattended agent cannot overspend. It
  covers setup in Claude Code, Codex and other compatible tools, model choice, and fixing
  errors. Not for editing or rendering an existing file on the machine (use an FFmpeg or Remotion
  skill); it only generates and transcribes.
type: skill
shelf: model
category: tooling
tags: [mcp, media, image, video, cost, pricing, official]
publisher: MartLLM
source:
  url: https://github.com/AL-Global-Org/martllm/tree/main/skills/uberllm
  license: MIT
install:
  claude-code: npx skills add AL-Global-Org/martllm --skill uberllm -a claude-code -y
  codex: npx skills add AL-Global-Org/martllm --skill uberllm -a codex -y
  cursor: npx skills add AL-Global-Org/martllm --skill uberllm -a cursor -y
agents: [claude-code, codex, cursor]
requires: ["a MartLLM API key (prepaid, no free tier)"]
cost: "The price shown before the call, no fee on top of it; prepaid credit"
useWhen:
  - An agent must generate or transcribe media and the spend has to be bounded first
notFor:
  - Cutting, reframing or rendering a file that already exists (use an FFmpeg or Remotion skill)
example:
  url: https://martllm.com/docs/mcp
  credit: MartLLM
  note: The MCP setup page, since the output is whatever media the request asks for
---

Standard hooks 3 (cost gates) and 4 (no bundled media) are the reason this card exists: the quote is a hard maximum passed to the call, not a warning, and the repo ships no media.

Verified while writing: `https://martllm.com/SKILL.md` returns 200 and is the canonical copy the repo tracks; the skill folder is `skills/uberllm/SKILL.md` (332 lines, frontmatter name/description/license present, references one level deep). The keyless endpoint `https://api.martllm.com/mcp/public` answers `initialize` and `tools/list` without a key, so a reviewer can read the tool surface and price catalogue before any account exists. It answers 405 to a plain GET, which is correct for Streamable HTTP.

One naming note for the card, if you want it: the skill folder is still called `uberllm` from the old product name, so install commands use that name while the card says MartLLM. The list's own rule is that a name says the task, and the card name does.
