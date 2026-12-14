---
slug: ffmpeg-lufs-voiceover-mastering
name: Master voiceover audio to -14 LUFS and duck BGM locally with FFmpeg
summary: Measures raw voiceover WAV/MP3 loudness, applies two-pass FFmpeg loudnorm to -14 LUFS / -1.0 dBTP, and optionally sidechain-ducks background music cleanly.
description: >
  Local zero-cost FFmpeg audio mastering skill for Shorts, TikTok, Reels, and YouTube narration. Runs Pass-1 loudnorm measurement, applies linear Pass-2 mastering targeting -14 LUFS and <= -1.0 dBTP (48 kHz WAV/AAC), optionally applies sidechain BGM ducking, enforces non-destructive writes (-n), and verifies post-render integrated loudness and true peak. Not for AI speech synthesis or voice cloning (pair with a TTS skill first).
type: skill
shelf: workflow
category: audio
tags: [ffmpeg, audio, lufs, mastering, voiceover, shorts]
publisher: ShortsCutAI
source:
  url: https://github.com/rhinorescuejason-cpu/ai-video-agent-skills/tree/main/skills/ffmpeg-lufs-voiceover-mastering
  license: MIT
install:
  claude-code: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill ffmpeg-lufs-voiceover-mastering -a claude-code
  codex: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill ffmpeg-lufs-voiceover-mastering -a codex
  cursor: npx skills add rhinorescuejason-cpu/ai-video-agent-skills --skill ffmpeg-lufs-voiceover-mastering -a cursor
agents: [claude-code, codex, cursor]
requires: ["ffmpeg", "ffprobe"]
cost: "Free (100% local FFmpeg processing)"
useWhen:
  - Voiceover tracks from microphones or AI TTS sound too quiet, uneven, or clipped on YouTube Shorts, TikTok, or Reels
  - Background music clashes with spoken dialogue and needs automatic sidechain ducking
notFor:
  - Generating AI speech from text (use a TTS or voice cloning skill first)
---

Tested locally on macOS with FFmpeg 9.0.1 on synthetic voice + music stems: verified `-14.02 LUFS` integrated loudness, `-6.81 dBTP` true peak, and 0 clipped frames. Also merged upstream in `sickn33/agentic-awesome-skills` (PR #2972). Web guide: https://shortscutai.com/skills/ffmpeg-lufs-voiceover-mastering
