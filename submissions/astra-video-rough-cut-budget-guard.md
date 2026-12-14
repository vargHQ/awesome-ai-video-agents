---
slug: astra-video-rough-cut-budget-guard
name: Chunk long videos for GPT-6.3 Astra rough cuts under the 272K token cliff
summary: Probes master footage, segments 10-minute 720p FFmpeg analysis proxies under GPT-6.3 Astra 272K input-token tier, emits a bounded JSON EDL, and cuts from the high-res master.
description: >
  Budget-safe rough-cut pipeline for analyzing 20-90 minute podcasts, interviews, or talking-head videos with native audio+video models such as GPT-6.3 Astra. Pre-segments footage locally into 10-minute 720p proxies so API requests stay below the 272K long-context 2x pricing cliff, caps Persistent Mode analysis passes to emit a structured master-timestamp JSON EDL, and renders frame-accurate clips directly from the untouched master via non-destructive FFmpeg (-n). Not for generating synthetic video pixels from text prompts.
type: skill
shelf: workflow
category: editing
tags: [ffmpeg, rough-cut, editing, gpt-6-3-astra, podcasts, budget-guard]
publisher: ShortsCutAI
source:
  url: https://github.com/rhinorescuejason-cpu/ai-video-agent-skills/tree/main/skills/astra-video-rough-cut-budget-guard
  license: MIT
install:
  claude-code: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill astra-video-rough-cut-budget-guard -a claude-code
  codex: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill astra-video-rough-cut-budget-guard -a codex
  cursor: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill astra-video-rough-cut-budget-guard -a cursor
agents: [claude-code, codex, cursor]
requires: ["ffmpeg", "ffprobe", "OpenAI GPT-6.3 Astra (Codex, ChatGPT Work, or API) or multimodal video agent"]
cost: "Local FFmpeg proxy & master cutting are free; model API spend depends on chunk count (keeps requests below the 272K 2x input tier)"
useWhen:
  - Analyzing long raw podcasts or talking-head shoots with GPT-6.3 Astra without triggering 2x long-context pricing or runaway Persistent Mode loops
  - Extracting frame-accurate master clips from a structured JSON Edit Decision List
notFor:
  - Text-to-video pixel generation or 1-click cloud active-speaker split-screen layouts
---

Tested FFmpeg proxy segmentation and non-destructive `-n` master extraction locally with FFmpeg/FFprobe. Includes companion free browser cost estimator (https://shortscutai.com/calculators/gpt-6-3-astra-video-cost-calculator) and web guide (https://shortscutai.com/skills/astra-video-rough-cut-budget-guard).
