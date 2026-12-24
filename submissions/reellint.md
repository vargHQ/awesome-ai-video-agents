---
slug: reellint
name: Check a vertical video before publishing
summary: Inspect an exported MP4 for HDR tags, quiet audio, opening silence and streaming layout. Review platform controls over four frames in a local HTML report.
description: ReelLint checks a finished render with FFprobe and FFmpeg and writes an offline report. Editors can compare safe zones and inspect silence before deciding which fixes to apply. It does not cut highlights from long videos.
type: skill
shelf: workflow
category: shorts
tags: [shorts, ffmpeg, audio, reels]
publisher: Yash Kumawat
source:
  url: https://github.com/1Yashkumawat/reellint
  license: MIT
install:
  claude-code: npx skills add 1Yashkumawat/reellint --skill reellint -a claude-code
  codex: npx skills add 1Yashkumawat/reellint --skill reellint -a codex
agents: [claude-code, codex]
requires: ["Python 3.9+", "pip install reellint", "ffmpeg", "ffprobe"]
cost: Free local processing
useWhen:
  - Check a final MP4 before uploading it as a Reel or Short
notFor:
  - Creating clips from a podcast or automatically locating faces
example:
  url: https://raw.githubusercontent.com/1Yashkumawat/reellint/main/assets/demo.gif
  credit: Yash Kumawat
  note: Synthetic clip with opening silence and HDR metadata shown in the HTML report
---

I maintain ReelLint. The synthetic demo passes the standard check after repair. Deep inspection still flags the opening silence and luma range.
