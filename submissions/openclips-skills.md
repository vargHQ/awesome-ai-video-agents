---
slug: openclips-skills
name: Produce brand-consistent multi-model video ads and reels with OpenClips Skills
summary: Pairs image, video, presenter, voice, SFX, and offline HyperFrames models into brand-locked campaigns with SQLite FTS5 Brand Memory and upfront Credit quotes.
description: >
  OpenClips Skills is an MIT open-source multi-model creative production engine and 9-tool MCP server from OpenClips.ai (by Coinis).
  It routes each production layer to the right model under one Credit wallet: Cast sheets and product keyframes (Seedream 5.5, Nano Banana Pro, GPT Image),
  scene-matched video and presenter takes (Seedance 2.5, Kling, Wan 3.0 First+Last Frame, Gemini Omni Flash), 48 kHz voiceover, music, and SFX mastered to -14 LUFS,
  plus $0 offline HyperFrames HTML/CSS motion graphics and Three.js/Blender 3D floor-plan cutaways. Includes 14 forkable Style Packs, 4-level client isolation
  (Workspace -> Account -> Board -> Run), SQLite FTS5 Brand Memory (Verdict -> Reflection), and an exact Credit quote before any paid render runs.
  Not for raw single-prompt clip generation without brand setup; use Hosted OpenClips MCP (https://mcp.openclips.ai) for zero-install quick generations.
type: skill
shelf: workflow
category: ads
tags: [video-ads, multi-model, mcp, hyperframes, brand-memory, reels, ugc, style-packs]
publisher: OpenClips.ai (by Coinis)
source:
  url: https://github.com/openclips/skills
  license: MIT
install:
  claude-code: claude plugin marketplace add openclips/skills && claude plugin install openclips@openclips
  codex: codex plugin marketplace add openclips/skills && codex plugin add openclips@openclips
  cursor: npx skills add openclips/skills
  gemini-cli: npx -y skills add openclips/skills --skill '*' --yes --global
  grok: grok plugin marketplace add openclips/skills && grok plugin install openclips@openclips
agents: [claude-code, codex, cursor, gemini-cli, grok]
requires: ["uv or Python 3.12+", "Node.js 22+ for local HyperFrames rendering", "OPENCLIPS_API_KEY (optional; local planning, Memory, and HyperFrames run at $0)"]
cost: "Local planning, Brand Memory, HyperFrames, and 3D floor plans are $0; paid media calls return an exact Credit Estimate before spend (Hosted MCP includes 30 free signup Credits, no card)"
useWhen:
  - A brand or agency needs repeatable, brand-locked multi-model video ads, reels, carousels, or 3D floor-plan cutaways with persistent creative memory across runs
  - You want upfront Credit cost transparency before running video, image, voice, music, or SFX models from Claude Code, Codex, Cursor, or Gemini CLI
notFor:
  - One-off unstyled raw model clip calls where no Brand Board, Style Pack, or multi-model assembly is needed
example:
  url: https://media.openclips.ai/site/skills/v1/showreel.mp4
  credit: OpenClips.ai (by Coinis)
  note: Multi-model production showreel combining AI visuals, motion graphics, and synced audio via OpenClips Skills
---

Tested in Claude Code, OpenAI Codex CLI, Cursor, Gemini CLI, and Google Antigravity (`v0.5.7`, MIT license, `tools/validate.py` + 267 offline tests passing). Full skills hub at https://openclips.ai/skills/ and hosted OAuth MCP endpoint at https://mcp.openclips.ai.
