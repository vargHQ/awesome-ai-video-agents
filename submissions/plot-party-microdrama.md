---
slug: plot-party-microdrama
name: Storyboard and generate 9:16 microdramas via Plot Party MCP
summary: "Turns a script scene into reference-locked 9:16 keyframes, multi-shot MP4 video clips across Seedance, Kling, and Veo, and dialogue audio via Plot Party's hosted MCP."
description: >
  Takes a script scene or story outline, checks Plot Party workspace credit balance first, generates
  character turnaround and 9:16 (1080x1920) shot keyframe drafts for user approval, and renders
  reference-consistent MP4 video shots and dialogue/narration audio tracks through the official
  hosted Plot Party Streamable HTTP MCP server (https://plotparty.ai/mcp, 7 tools and 6 model
  catalog resources covering Seedance 2.5, Kling 4.0, Google Veo 3.1, and MiniMax H3). It is NOT
  for cutting or captioning existing long-form recordings or podcasts (use a footage clipping
  workflow skill instead).
type: skill
shelf: workflow
category: story
tags: [microdrama, storyboard, character-consistency, mcp, seedance, kling]
publisher: Plot Party (Third Space AI Inc.)
source:
  url: https://github.com/kayee-rgb/plot-party-mcp
  license: MIT
install:
  claude-code: npx skills add kayee-rgb/plot-party-mcp --skill plot-party-microdrama -a claude-code
  codex: npx skills add kayee-rgb/plot-party-mcp --skill plot-party-microdrama -a codex
  cursor: npx skills add kayee-rgb/plot-party-mcp --skill plot-party-microdrama -a cursor
  gemini-cli: npx skills add kayee-rgb/plot-party-mcp --skill plot-party-microdrama -a gemini-cli
  openclaw: npx skills add kayee-rgb/plot-party-mcp --skill plot-party-microdrama -a openclaw
agents: [claude-code, codex, cursor, gemini-cli, openclaw]
requires: ["A Plot Party account connected via OAuth 2.1 or scoped bearer token to https://plotparty.ai/mcp"]
cost: "Calls get_credit_balance and quotes per-model Plot Party credit cost before generating draft keyframes or final MP4 shots"
useWhen:
  - Turning a script scene or outline into multi-shot 9:16 vertical microdrama video clips with locked character references
  - Driving Seedance, Kling, Veo, or MiniMax storyboard and shot generation from an MCP-enabled coding agent
notFor:
  - Cutting highlights or burning captions onto existing long-form video recordings or podcasts (use a podcast clipper skill)
example:
  url: https://plotparty.ai/tools/ai-microdrama-generator
  credit: Plot Party (Third Space AI Inc.)
  note: Multi-shot 9:16 microdrama storyboard, character reference continuity, and final video examples on Plot Party
---

Note to the reviewer:
- Tested with Claude Code and Cursor against the official hosted Streamable HTTP MCP server (`https://plotparty.ai/mcp`, developer guide: `https://plotparty.ai/guide/mcp`).
- The skill folder lives at `skills/plot-party-microdrama/SKILL.md` in `https://github.com/kayee-rgb/plot-party-mcp` (MIT licensed) and enforces `get_credit_balance` + draft keyframe approval checkpoints before spending credits on final video renders.
