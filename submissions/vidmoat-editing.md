---
slug: vidmoat-editing
name: Edit existing footage on a reviewable timeline with Vidmoat
summary: Editing craft manual for agents driving the hosted Vidmoat video editor over MCP. Uploaded footage in, a reviewed edit on a real multi-track timeline, MP4 out.
description: >
  An editing craft manual for an AI agent driving Vidmoat, a hosted AI video editor, over MCP.
  It covers pacing targets by format, title dwell time, audio levels, colour intent and the
  mechanics that most often cost a run, so the agent can import footage, apply timeline edits,
  preview frames and render an MP4 that a person can review and adjust on the timeline.
  It is not a text-to-video generation skill.
type: skill
shelf: guide
category: editing
tags: [video-editing, mcp, uploaded-footage, captions, pacing, audio, mp4]
publisher: Vidmoat (Buzz Innovations Ltd)
source:
  url: https://github.com/fredabila/vidmoat-skill
  license: CC-BY-4.0
install:
  claude-code: npx skills add fredabila/vidmoat-skill -a claude-code
  codex: npx skills add fredabila/vidmoat-skill -a codex
  cursor: npx skills add fredabila/vidmoat-skill -a cursor
agents: [claude-code, codex, cursor]
requires:
  - A client connected to the remote Vidmoat MCP server at https://api.vidmoat.com/api/mcp (Streamable HTTP)
  - A Vidmoat account; MCP test keys are free on every plan, live MCP needs Studio ($49/month) or above
cost: >
  The skill itself is free (CC BY 4.0). Test API keys are free on every Vidmoat plan; live MCP and API
  access need the Studio plan ($49/month) or above (https://www.vidmoat.com/pricing).
useWhen:
  - An agent should edit footage the user uploaded and return an MP4 the user can review on a real timeline
  - An agent needs editing craft guidance: pacing, captions, title dwell time, audio levels and colour intent
notFor:
  - Generating new video from a text prompt; this skill is about editing existing footage
---

Submitted by Frederick Abila, founder of Vidmoat. The canonical copy of the skill is
https://www.vidmoat.com/skill.md; the GitHub repo mirrors it daily. Registry name of the MCP
server: com.vidmoat/vidmoat. No example clip is attached.
