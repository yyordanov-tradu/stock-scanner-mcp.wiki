# stock-scanner-mcp Wiki

A modular MCP server that gives Claude Code real-time access to stock and crypto market data. Scan markets, check technicals, monitor insider trades, analyze options flow, track earnings and economic events — all from your terminal.

**49 tools** across **10 modules** — 7 modules work with zero API keys.
**17 trading skills** — ready-made workflows like `/morning-briefing`, `/risk-check AAPL`.

## Pages

- **[Installation & Setup](Installation-&-Setup)** — Get running in 2 minutes
- **[Tool Reference](Tool-Reference)** — Complete reference for all 49 tools
- **[Trading Skills](Trading-Skills)** — 17 ready-made Claude Code workflows
- **[Sidecar HTTP API](Sidecar-HTTP-API)** — REST endpoints for non-MCP clients (50 routes)
- **[Example Prompts](Example-Prompts)** — Copy-paste prompts for common workflows
- **[Advanced Strategies](Advanced-Strategies)** — Multi-tool analysis chains for serious research
- **[API Keys & Rate Limits](API-Keys-&-Rate-Limits)** — Free tier limits, caching, and best practices
- **[FAQ & Troubleshooting](FAQ-&-Troubleshooting)** — Common issues and solutions

## Quick Start

```json
{
  "mcpServers": {
    "stock-scanner": {
      "command": "npx",
      "args": ["-y", "stock-scanner-mcp"]
    }
  }
}
```

Then just ask Claude:

> "What are the top gaining stocks today?"

That's it. 31 tools work immediately with no API keys.

## Trading Skills

Install 17 ready-made trading workflows as Claude Code slash commands:

```bash
npx stock-scanner-mcp install-skills
```

Then type `/morning-briefing`, `/analyze-stock AAPL`, `/risk-check TSLA` in Claude Code. See [Trading Skills](Trading-Skills) for the full catalog.
