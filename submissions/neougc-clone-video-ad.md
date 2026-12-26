---
slug: neougc-clone-video-ad
name: NeoUGC Clone Video Ad & Price Check
summary: Splits a reference TikTok or Meta ad into timed beats, quotes live USD cost across 15 native-audio video models, and rebuilds a 9:16 UGC ad for your product.
description: >
  Open-source Agent Skills suite (MIT) for paid-social UGC video ad production from Claude Code, Cursor, or Codex.
  Includes three coordinated skills: clone-video-ad (analyzes a reference ad shot by shot into timed beats, rewrites spoken hooks for your brand brief, and outputs a 9:16 720p/1080p MP4 render plan), price-check (quotes exact USD credit cost before rendering across 15 native-audio models starting at $0.30/6s MiniMax H3 up to Veo 3.1 and Seedance 2.5), and ad-formula-finder (proven UGC hook structures).
  Also pairs with NeoUGC's remote MCP server at https://neougc.com/mcp. Not for 3D Blender/Remotion code-driven motion graphics or long 60-minute single-take webinars.
type: skill
shelf: workflow
category: ads
tags: [ugc, ads, tiktok, reels, remake, pricing, mcp]
publisher: NeoUGC
source:
  url: https://github.com/neougc/agent-skills
  license: MIT
install:
  claude-code: npx skills add neougc/agent-skills --skill clone-video-ad -a claude-code
  codex: npx skills add neougc/agent-skills --skill clone-video-ad -a codex
  cursor: npx skills add neougc/agent-skills --skill clone-video-ad -a cursor
agents: [claude-code, codex, cursor]
requires: ["curl or python3 for local inspection", "optional NeoUGC API key for cloud video rendering (price-check and brief analysis work free)"]
cost: "Free for formula search, local ad analysis, and live USD quotes; cloud 18s 3-scene native-audio drafts start at $0.90 (MiniMax H3) on NeoUGC"
useWhen:
  - You want to break down a winning 15-30s TikTok or Meta ad beat by beat, quote exact multi-model USD costs up front, and adapt it for your own product photo
notFor:
  - Programmatic React/Remotion kinetic motion graphics (use remotion skills instead) or 60-minute single-take corporate webinars
example:
  url: https://raw.githubusercontent.com/neougc/agent-skills/main/assets/sample-ad.mp4
  credit: NeoUGC
  note: Sample 9:16 multi-scene native-audio UGC ad generated via the NeoUGC workflow
---

Tested in Claude Code and Cursor with `skills/clone-video-ad/SKILL.md`, `skills/price-check/SKILL.md`, and `skills/ad-formula-finder/SKILL.md`.
Enforces cost gating up front via `price-check` (`https://neougc.com/api/pricing`) before any paid render starts, and pairs with the hosted remote MCP server documented at `https://neougc.com/mcp`.
