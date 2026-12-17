# Chao Roaming eSIM — MCP server

Public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for
[Chao Roaming](https://chaoroaming.com), an independent shop selling prepaid travel data eSIMs
for 200+ countries and regions.

Ask your AI assistant things like *"Which eSIM should I buy for 10 days in Japan with about
15 GB?"* or *"Cheapest data for a trip to Thailand, Vietnam and Cambodia?"* and it gets live
plans, prices and the page to buy each one.

- **Endpoint:** `https://chaoroaming.com/mcp` (Streamable HTTP)
- **Auth:** none — read-only, no account, no API key
- **Registry name:** `com.chaoroaming/esim` ([official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.chaoroaming))
- **Languages:** English, Spanish, French, Portuguese, Italian, German, Arabic · **Currencies:** USD, EUR

> This repository holds only the public description of the server (`server.json` and this
> README). The server itself runs at chaoroaming.com; its source is not published.

## Tools

| Tool | What it does |
|---|---|
| `search_esim_plans` | eSIM data plans for one destination, filtered by trip length and data need, with prices and the buy link |
| `recommend_plan_for_trip` | Cheapest set of plans for a multi-country itinerary (per-country vs regional/global plans) |
| `list_destinations` | Every country and region on sale, with the starting price |
| `get_destination_info` | Networks used, 5G, regional coverage, ID requirements and practical facts for a destination |
| `check_device_compatibility` | Whether a phone model supports eSIM (and the carrier-unlock requirement) |
| `get_help` | Answers from the FAQ and install guides |
| `find_hotels` | Links to search hotels for a destination and dates |
| `find_activities` | Links to browse tours and activities for a destination |

All tools are read-only: they never buy, book or store anything. Purchases happen on the website.

## Connect

**Claude (claude.ai / Desktop):** Settings → Connectors → *Add custom connector* → URL
`https://chaoroaming.com/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http chaoroaming https://chaoroaming.com/mcp
```

**Cursor / VS Code / other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "chaoroaming": { "type": "http", "url": "https://chaoroaming.com/mcp" }
  }
}
```

**ChatGPT:** add it as a connector (developer mode) with the same URL.

## Other machine-readable resources

- [`/llms.txt`](https://chaoroaming.com/llms.txt) — overview for language models
- [`/feeds/catalog.json`](https://chaoroaming.com/feeds/catalog.json) and [`.csv`](https://chaoroaming.com/feeds/catalog.csv) — full public catalogue, refreshed hourly

## Contact

info@chaoroaming.com · Chao Roaming is operated by HACKESP LLC (New Mexico, USA).
