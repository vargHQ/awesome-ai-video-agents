---
slug: remotion-astra-vertical-shorts-qc
name: Render 1080x1920 Remotion Shorts with safe-zone margins and -14 LUFS QC
summary: Measures voiceover duration via ffprobe, builds 9:16 Remotion React compositions inside platform UI safe zones, renders low-res drafts first, and verifies H.264 MP4 output.
description: >
  Deterministic 1080x1920 (9:16) vertical motion-graphics workflow for pairing GPT-6.3 Astra, Codex, or Claude Code with Remotion. Locks durationInFrames to measured ffprobe voiceover seconds, enforces cross-platform Shorts/TikTok/Reels safe-zone margins (top 269px, bottom 460px, right 184px) plus optional Instagram 4:5 grid bounds, renders 540p draft previews before 1080x1920 H.264 yuv420p masters, and verifies stream specs and -14 LUFS loudness. Not for editing raw talking-head camera footage (use an FFmpeg silence-cutting or clipping skill instead).
type: skill
shelf: workflow
category: shorts
tags: [remotion, shorts, react, safe-zone, motion-graphics, ffmpeg]
publisher: ShortsCutAI
source:
  url: https://github.com/rhinorescuejason-cpu/ai-video-agent-skills/tree/main/skills/remotion-astra-vertical-shorts-qc
  license: MIT
install:
  claude-code: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill remotion-astra-vertical-shorts-qc -a claude-code
  codex: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill remotion-astra-vertical-shorts-qc -a codex
  cursor: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill remotion-astra-vertical-shorts-qc -a cursor
agents: [claude-code, codex, cursor]
requires: ["Node.js >= 20", "remotion", "ffmpeg", "ffprobe"]
cost: "Skill is MIT and local rendering is free for individuals/small teams (<=3); Remotion requires a Company License for larger organizations"
useWhen:
  - Building code-driven 1080x1920 React motion graphics, data cards, or SaaS demos timed to exact voiceover audio
  - Enforcing YouTube Shorts, TikTok, and Instagram Reels safe-zone padding automatically in Remotion
notFor:
  - Plain HTML/CSS rendering without React (use HyperFrames) or raw camera talking-head captioning
---

Web guide: https://shortscutai.com/skills/remotion-astra-vertical-shorts-qc. Companion free 1080x1920 transparent safe-zone PNG overlay generator: https://shortscutai.com/calculators/shorts-safe-zone-checker.
