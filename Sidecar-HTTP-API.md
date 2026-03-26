# Sidecar HTTP API

The sidecar exposes all stock-scanner-mcp tools as HTTP endpoints for non-MCP clients (chat UIs, web apps, scripts). Runs on port 3100 by default.

## Starting the Sidecar

```bash
npx stock-scanner-sidecar
# or with custom port:
npx stock-scanner-sidecar --port 8080
```

Environment variables: same as the MCP server (`FINNHUB_API_KEY`, `ALPHA_VANTAGE_API_KEY`, `FRED_API_KEY`).

## Endpoints (50 routes)

### Health

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check — returns `{"status": "ok"}` |

### TradingView (10 routes)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| POST | `/tradingview/scan` | (JSON body) | Custom stock scan with filters |
| GET | `/tradingview/quote` | `tickers` (comma-sep) | Stock quotes (15min delayed) |
| GET | `/tradingview/technicals` | `tickers`, `timeframe?` | Technical indicators |
| GET | `/tradingview/compare` | `tickers` (comma-sep) | Compare 2-5 stocks |
| GET | `/tradingview/top-gainers` | `exchange?`, `limit?`, `include_otc?` | Top gaining stocks |
| GET | `/tradingview/top-losers` | `exchange?`, `limit?`, `include_otc?` | Top losing stocks |
| GET | `/tradingview/top-volume` | `exchange?`, `limit?`, `include_otc?` | Highest volume stocks |
| GET | `/tradingview/market-indices` | — | VIX, S&P 500, NASDAQ, Dow |
| GET | `/tradingview/sector-performance` | — | 11 sector ETFs with W/M/3M/YTD |
| GET | `/tradingview/volume-breakout` | `exchange?`, `limit?` | Unusual volume stocks (2x+ avg) |

### TradingView Crypto (4 routes)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| POST | `/tradingview-crypto/scan` | (JSON body) | Custom crypto scan |
| GET | `/tradingview-crypto/quote` | `symbols` (comma-sep) | Crypto quotes |
| GET | `/tradingview-crypto/technicals` | `symbols`, `timeframe?` | Crypto technicals |
| GET | `/tradingview-crypto/top-gainers` | `exchange?`, `limit?` | Top gaining crypto |

### Finnhub (9 routes, requires FINNHUB_API_KEY)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| GET | `/finnhub/company-news` | `symbol`, `from`, `to`, `limit?` | Company news |
| GET | `/finnhub/earnings` | `from`, `to`, `symbol?` | Earnings calendar |
| GET | `/finnhub/analyst-ratings` | `symbol` | Analyst recommendations |
| GET | `/finnhub/short-interest` | `symbol` | Short interest data |
| GET | `/finnhub/market-news` | `category?`, `limit?` | Market news |
| GET | `/finnhub/company-profile` | `symbol` | Company profile |
| GET | `/finnhub/peers` | `symbol` | Peer companies |
| GET | `/finnhub/market-status` | `exchange?` | Exchange open/closed |
| GET | `/finnhub/quote` | `symbol` | Real-time quote |

### SEC EDGAR (7 routes)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| GET | `/sec-edgar/filings` | `query`, `dateRange?`, `forms?`, `tickers?`, `limit?` | Search filings |
| GET | `/sec-edgar/company-filings` | `ticker`, `forms?`, `limit?` | Company filings |
| GET | `/sec-edgar/company-facts` | `ticker` | XBRL financial facts |
| GET | `/sec-edgar/insider-trades` | `ticker`, `limit?` | Insider transactions (Form 4) |
| GET | `/sec-edgar/institutional-holdings` | `query`, `limit?` | 13F holdings |
| GET | `/sec-edgar/ownership-filings` | `ticker`, `limit?` | 13D/13G filings |
| GET | `/edgar/filings` | (same as /sec-edgar/filings) | Alias route |

### Options (6 routes)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| GET | `/options/chain` | `symbol`, `expiration?` | Full options chain with Greeks |
| GET | `/options/expirations` | `symbol` | Available expiry dates |
| GET | `/options/unusual-activity` | `symbol`, `volume_oi_ratio?`, `min_volume?`, `side?` | Unusual options activity |
| GET | `/options/max-pain` | `symbol`, `expiration?` | Max pain calculation |
| GET | `/options/implied-move` | `symbol`, `expiration?` | ATM straddle implied move |
| GET | `/options/put-call-ratio` | `type?`, `days?` | CBOE put/call ratio |

### Sentiment (2 routes)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| GET | `/sentiment/fear-greed` | — | CNN Fear & Greed Index |
| GET | `/sentiment/crypto-fear-greed` | — | Crypto Fear & Greed |

### FRED (4 routes, requires FRED_API_KEY)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| GET | `/fred/indicator` | `series` | Latest indicator value |
| GET | `/fred/calendar` | `limit?` | Economic calendar |
| GET | `/fred/indicator-history` | `series`, `startDate`, `endDate`, `units?` | Historical values |
| GET | `/fred/search` | `query`, `limit?` | Search FRED series |

### Alpha Vantage (5 routes, requires ALPHA_VANTAGE_API_KEY)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| GET | `/alpha-vantage/quote` | `symbol` | Stock quote |
| GET | `/alpha-vantage/daily` | `symbol`, `limit?` | Daily OHLCV |
| GET | `/alpha-vantage/overview` | `symbol` | Company fundamentals |
| GET | `/alpha-vantage/earnings` | `symbol`, `limit?` | Earnings history |
| GET | `/alpha-vantage/dividends` | `symbol` | Dividend history |

### CoinGecko (3 routes)

| Method | Path | Query Params | Description |
|--------|------|-------------|-------------|
| GET | `/coingecko/coin` | `coinId` | Coin detail |
| GET | `/coingecko/trending` | — | Trending coins |
| GET | `/coingecko/global` | — | Global crypto stats |

## Example Requests

```bash
# Stock quote
curl "http://localhost:3100/tradingview/quote?tickers=AAPL,MSFT"

# Technicals with timeframe
curl "http://localhost:3100/tradingview/technicals?tickers=AAPL&timeframe=1h"

# Market indices
curl "http://localhost:3100/tradingview/market-indices"

# Insider trades
curl "http://localhost:3100/sec-edgar/insider-trades?ticker=AAPL&limit=10"

# Options chain
curl "http://localhost:3100/options/chain?symbol=AAPL"

# Custom stock scan (POST)
curl -X POST "http://localhost:3100/tradingview/scan" \
  -H "Content-Type: application/json" \
  -d '{"filters":[{"left":"RSI","operation":"less","right":30}],"limit":10}'
```

## CORS

The sidecar allows requests from `localhost` origins on any port. Preflight `OPTIONS` requests return appropriate headers.

## Error Handling

- `400` — Missing or invalid parameters
- `404` — Unknown route, or API key not configured for gated modules
- `500` — Upstream API failure

All errors return JSON: `{"error": "message"}`.
