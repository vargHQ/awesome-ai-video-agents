---
slug: ai-video-pricing
name: Query live AI video pricing and cost-per-clip budgets
summary: "Compare live $/sec and 3x retry-tax usable clip costs across 53 platforms and 31 video models (Kling 4.0, Seedance 2.5, Wan 3.0, Veo 3.1) via Remote MCP, CLI, or CC BY 4.0 JSON API."
description: >
  Queries AIVideoWatch's daily-synced, evidence-verified pricing dataset and usable cost-per-clip
  benchmark across 53 AI video platforms and 31 canonical models (including Kling 4.0, Seedance 2.5,
  Wan 3.0, Google Veo 3.1, Magi-2, and Runway Gen-4.5). Given a model slug, clip duration,
  resolution, or budget constraint, it returns normalized $/second rates, 1x raw vs. 2.5x-3x
  retry-tax usable clip budgets, cheapest retail subscriptions vs. direct pay-per-second APIs,
  cross-platform arbitrage spreads (up to 19x), credit rollover rules, watermarks, and commercial
  rights. Accessible via Remote Streamable HTTP MCP (https://aivideowatch.com/api/mcp),
  npx -y aivideowatch mcp, Agent Skill (SKILL.md), and unauthenticated CC BY 4.0 JSON/CSV endpoints.
  It is NOT a video generator or renderer: pair it with a video generation skill to create clips.
type: skill
shelf: model
category: tooling
tags: [pricing, cost-per-clip, mcp, arbitrage, benchmarking, api]
publisher: AIVideoWatch
source:
  url: https://github.com/watchingyourback1/ai-video-pricing-index
  license: CC-BY-4.0
install:
  claude-code: npx skills add watchingyourback1/ai-video-pricing-index --skill ai-video-pricing -a claude-code
  codex: npx skills add watchingyourback1/ai-video-pricing-index --skill ai-video-pricing -a codex
  cursor: npx skills add watchingyourback1/ai-video-pricing-index --skill ai-video-pricing -a cursor
  gemini-cli: npx skills add watchingyourback1/ai-video-pricing-index --skill ai-video-pricing -a gemini-cli
  openclaw: npx skills add watchingyourback1/ai-video-pricing-index --skill ai-video-pricing -a openclaw
agents: [claude-code, codex, cursor, gemini-cli, openclaw]
requires: ["Network access to https://aivideowatch.com/api/mcp or https://aivideowatch.com/api/v1/pricing.json (no API key required)"]
cost: "Free and unauthenticated (CC BY 4.0 open dataset, Remote MCP, and CLI)."
useWhen:
  - Routing or budgeting an AI video workflow across Kling 4.0, Seedance 2.5, Wan 3.0, Veo 3.1, Magi-2, or Runway Gen-4.5
  - Comparing subscription credit packs vs. direct pay-per-second API costs with 2.5x-3x retry tax
notFor:
  - Generating, editing, or rendering video files directly (use a video model generation skill)
example:
  url: https://aivideowatch.com/api/v1/chart/flagships.svg
  credit: AIVideoWatch
  note: Live flagship 1080p AI video cost-per-clip benchmark chart across subscriptions and direct APIs
---

Note to the reviewer:
- Tested with Claude Code, Codex, Cursor, and Gemini CLI via both `SKILL.md` (`npx skills add watchingyourback1/ai-video-pricing-index --skill ai-video-pricing`) and the official Remote Streamable HTTP MCP server (`https://aivideowatch.com/api/mcp`, Registry ID `com.aivideowatch/pricing-mcp`) / local stdio MCP (`npx -y aivideowatch mcp`).
- Live dataset and benchmark methodology are open under CC BY 4.0 (`https://github.com/watchingyourback1/ai-video-pricing-index`, Technical Note DOI `10.5281/zenodo.24724427`).
