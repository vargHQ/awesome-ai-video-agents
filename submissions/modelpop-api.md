---
slug: modelpop-api
name: Generate video and images via ModelPop AI API and MCP
summary: Unified multimodal API and MCP server (hosted HTTP at modelpop.dev/mcp + stdio) for Sand AI Magi-2, HappyWan, Seedance 2.5 4K, MiniMax-H3, Wan 3.0, and Midjourney.
description: >
  Official Agent Skill and MCP server for ModelPop AI (https://modelpop.dev), a unified pay-as-you-go
  multimodal API gateway supporting Sand AI Magi-2 (1080p audio-video), Alibaba HappyWan (Wan 4, 2-45s),
  ByteDance Seedance 2.5 (incl. native 4K), MiniMax-H3, Wan 3.0, Grok Imagine Video 1.5, GPT Image 2.6,
  Nano Banana 3/Pro, and Midjourney V8.2/V7 (no Discord). Connect via Hosted Remote Streamable HTTP MCP
  (https://modelpop.dev/mcp), local stdio (npx -y modelpop-mcp-server), or install the skill
  (npx skills add modelpop-ai/skills) for live /api/pricing discovery, exact per-family payloads,
  Idempotency-Key retry protection, and automatic $0 failed-job refunds. Not for local offline FFmpeg
  cutting or Remotion timeline rendering; use varg-ai or hyperframes for local post-production.
type: skill
shelf: model
category: tooling
tags: [video-generation, mcp, seedance, magi-2, happywan, minimax, multimodal, api]
publisher: ModelPop AI
source:
  url: https://github.com/modelpop-ai/skills
  license: MIT
install:
  claude-code: npx skills add modelpop-ai/skills --skill modelpop-api -a claude-code
  codex: npx skills add modelpop-ai/skills --skill modelpop-api -a codex
  cursor: npx skills add modelpop-ai/skills --skill modelpop-api -a cursor
  gemini-cli: npx skills add modelpop-ai/skills --skill modelpop-api -a gemini-cli
  openclaw: npx skills add modelpop-ai/skills --skill modelpop-api
agents: [claude-code, codex, cursor, gemini-cli, openclaw]
requires:
  - "MODELPOP_API_KEY from https://modelpop.dev (optional for public /api/pricing discovery)"
  - "Node.js 18+ or an MCP client connected to https://modelpop.dev/mcp or npx -y modelpop-mcp-server"
cost: "MIT skill & MCP server ($0/mo); pay-as-you-go API packs from $5 with automatic $0 refunds on failed tasks"
useWhen:
  - "Generating AI video or images across magi-2, happywan, seedance-2.5, MiniMax-H3, Wan 3.0, or Midjourney via one OpenAI-compatible API or MCP"
  - "Connecting an agent to Hosted Remote HTTP MCP (https://modelpop.dev/mcp), stdio (npx -y modelpop-mcp-server), or live /api/pricing discovery"
notFor:
  - "Offline FFmpeg transcoding, local timeline cutting, or Remotion caption rendering (use varg-ai or hyperframes)"
---

Official ModelPop AI submission. Verified skill repository at https://github.com/modelpop-ai/skills (MIT), npm MCP package `modelpop-mcp-server`, and remote Streamable HTTP MCP at https://modelpop.dev/mcp.
