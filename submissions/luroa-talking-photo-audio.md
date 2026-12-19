---
slug: luroa-talking-photo-audio
name: Luroa Dual-Engine Audio-Video & Talking-Photo Planner
summary: Times quoted spoken lines for 4-15s MiniMax H3 native-audio clips, splits multi-shot extensions, and computes 8-ratio 4K DPI frames for Luroa AI.
description: >
  Unlimited AI video & image generator on paid plans: print-sharp pictures and videos that come back with their own sound, and no counter ticking while you work.
  This zero-dependency Agent Skill and Node.js CLI prepares structured shot cards before rendering on Luroa (https://luroa.ai/): it estimates WPM spoken duration with breath padding so dialogue finishes inside a 4-15s MiniMax H3 window, auto-splits longer narrations into tail-frame extension shots, computes 150/300 DPI print targets across 8 aspect ratios for GPT Image 2.6 (1K/2K/4K), and reads public read-only pricing.md and openapi.json specs. Not a cloud rendering API wrapper; actual generation runs interactively in the browser studio.
type: skill
shelf: model
category: shorts
tags: [talking-photo, native-audio, minimax-h3, gpt-image, storyboard, shorts]
publisher: Luroa Studio
source:
  url: https://github.com/ck1387/luroa-audio-video-skill
  license: MIT
install:
  claude-code: npx skills add ck1387/luroa-audio-video-skill --skill luroa-talking-photo-audio -a claude-code
  codex: npx skills add ck1387/luroa-audio-video-skill --skill luroa-talking-photo-audio -a codex
  cursor: npx skills add ck1387/luroa-audio-video-skill --skill luroa-talking-photo-audio -a cursor
  gemini-cli: npx skills add ck1387/luroa-audio-video-skill --skill luroa-talking-photo-audio -a gemini-cli
agents: [claude-code, codex, cursor, gemini-cli]
requires: ["Node.js 20+ (zero external npm dependencies)"]
cost: "CLI and skill are MIT open source ($0); Luroa browser studio plans start at $19.90/mo with free browser trial"
useWhen:
  - You need spoken dialogue lines timed cleanly inside 4-15s native-audio video clips before generating
  - You are pairing 1K/2K/4K stills with talking-photo or image-to-video audio animation across 8 aspect ratios
notFor:
  - Programmatic batch rendering over a paid headless video API (Luroa generation runs interactively in the web studio)
example:
  url: https://www.youtube.com/watch?v=W8uYcmldJ90
  credit: Luroa Studio
  note: Dual-engine 4K still to native-sound MiniMax H3 clip walkthrough on Luroa AI
---

Tested locally with Node.js 22 (`npm test` passes 5/5 unit tests; `node bin/luroa-av-skill.mjs specs` reads live public discovery endpoints). Verified YAML frontmatter fields against `scripts/validate.ts`.
