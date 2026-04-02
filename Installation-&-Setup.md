# Installation & Setup

## Prerequisites

- [Claude Desktop](https://claude.ai/download) (GUI) or [Claude Code](https://claude.ai/claude-code) (CLI) installed
- Node.js 20+

## Option 1: Connect to Claude Desktop (GUI)

Add the server to your configuration file:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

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

## Option 2: Connect to Claude Code (CLI)

Add to `~/.claude.json` (global) or `.mcp.json` (per-project):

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

This gives you **36 tools** across 8 modules immediately — no API keys needed.

## Option 3: With API Keys (All 54 Tools)

Add optional API keys to your `env` section for full access:

```json
{
  "mcpServers": {
    "stock-scanner": {
      "command": "npx",
      "args": ["-y", "stock-scanner-mcp"],
      "env": {
        "FINNHUB_API_KEY": "your-key",
        "ALPHA_VANTAGE_API_KEY": "your-key",
        "FRED_API_KEY": "your-key"
      }
    }
  }
}
```

All three keys are free:
- **Finnhub** — [Get free key](https://finnhub.io/register) (60 calls/min)
- **Alpha Vantage** — [Get free key](https://www.alphavantage.co/support/#api-key) (25 calls/day)
- **FRED** — [Get free key](https://fred.stlouisfed.org/docs/api/api_key.html) (no hard limit)

## Option 4: Select Specific Modules

Only want certain modules? Use `--modules`:

```json
{
  "mcpServers": {
    "stock-scanner": {
      "command": "npx",
      "args": ["-y", "stock-scanner-mcp", "--modules", "tradingview,options,sec-edgar"]
    }
  }
}
```

## Install Trading Skills

After setting up the MCP server, install 17 trading skills as Claude Code slash commands:

```bash
npx stock-scanner-mcp install-skills
```

Options:
- `--scope project` — install to current project only (instead of global)
- `--category macro` — install only one category
- `--list` — list available skills without installing
- `--force` — overwrite existing skills

See [Trading Skills](Trading-Skills) for the full catalog.

## Verify Installation

After adding the config, restart Claude (Desktop or Code) and ask:

> "What's the current price of AAPL?"

If you see a quote with price and volume data, you're set.

## Module Overview

| Module | Tools | API Key | What You Get |
|--------|-------|---------|--------------|
| tradingview | 10 | None | Stock scanning, quotes, technicals, sector performance, market indices |
| tradingview-crypto | 4 | None | Crypto scanning, quotes, technicals |
| sec-edgar | 6 | None | SEC filings, insider trades, institutional holdings |
| coingecko | 3 | None | Crypto details, trending coins, global market stats |
| options | 5 | None | Options chains, Greeks, unusual activity, max pain, implied move |
| options-cboe | 1 | None | Put/call ratio sentiment |
| sentiment | 2 | None | Market & crypto Fear & Greed sentiment |
| frankfurter | 5 | None | Forex exchange rates (31 currencies from ECB) |
| finnhub | 9 | `FINNHUB_API_KEY` | Real-time quotes, news, earnings, analyst ratings, short interest |
| alpha-vantage | 5 | `ALPHA_VANTAGE_API_KEY` | Quotes, daily prices, fundamentals, earnings, dividends |
| fred | 4 | `FRED_API_KEY` | Economic calendar, indicators (CPI, GDP, rates), historical data |
