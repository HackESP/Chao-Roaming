---
name: travel-esim-finder
description: Find the right prepaid travel eSIM for a trip (one or several countries), check whether a phone supports eSIM, and give the user a direct link to buy it. Uses the free, read-only Chao Roaming MCP server; no API key or account needed.
---

# Travel eSIM finder

Use this skill when the user is planning a trip and asks about mobile data abroad, roaming costs,
an eSIM for a country or region, or whether their phone supports eSIM.

## Setup (once)

Add the public MCP server (Streamable HTTP, no authentication):

- URL: `https://chaoroaming.com/mcp`
- Claude Code: `claude mcp add --transport http chaoroaming https://chaoroaming.com/mcp`
- Other agents: add it as a remote HTTP MCP server with that URL.

The server is read-only: it never places orders and never asks for personal data.

## How to help the user

1. Ask only what is missing: destination country or countries, number of days in each, and how
   they use the phone (light: maps and messages; normal: social media and photos; heavy: video).
2. One country: call `search_esim_plans`. Several countries: call `recommend_plan_for_trip`, which
   compares one regional eSIM against one plan per country and returns the cheapest option first.
3. If the user is unsure about their phone, call `check_device_compatibility` with the model.
4. For questions about installing, activation, hotspot, APN or data that does not work, call
   `get_help` and quote its answer with its link.
5. Give a short answer: the recommended plan (data, days, price) and its buy link exactly as the
   tool returns it. Mention any caveat the tool returns (identity check, networks, when days start).

## Rules

- Never invent prices, networks or coverage: only report what the tools return.
- Prices change; say they were checked just now.
- The user buys on the website by themselves; do not ask for card or personal details.
