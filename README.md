# @exchangerateapi/mcp-server

> **Exchange Rate API is now **AllRatesToday**.** This package keeps working against `exchange-rateapi.com`, but it is no longer updated. For new projects use [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) (or the hosted endpoint `https://allratestoday.com/api/mcp`) — the same real-time API plus official rates from 138 central banks and 66 tax and customs authorities. Docs: [allratestoday.com/docs](https://allratestoday.com/docs/).

[![Powered by Exchange-RateAPI](https://img.shields.io/badge/Powered%20by-Exchange--RateAPI-blueviolet.svg)](https://allratestoday.com)

[![npm](https://img.shields.io/npm/v/@exchangerateapi/mcp-server.svg)](https://www.npmjs.com/package/@exchangerateapi/mcp-server)
[![license](https://img.shields.io/npm/l/@exchangerateapi/mcp-server.svg)](https://github.com/Exchange-RateAPI/mcp-server/blob/main/LICENSE)

MCP server that gives AI coding tools (Claude Code, Cursor, Claude Desktop, Windsurf) access to real-time and historical currency exchange rates from [Exchange Rate API](https://allratestoday.com).

160+ currencies. Mid-market rates updated every 60 seconds, no retail spread.

## Quick Setup

### 1. Get a Free API Key

Sign up at [exchange-rateapi.com/register](https://exchange-rateapi.com/register/) — free tier, no credit card.

### 2. Add to Your MCP Client

**Claude Code** (`~/.claude/settings.json`):

```json
{
  "mcpServers": {
    "exchange-rateapi": {
      "command": "npx",
      "args": ["-y", "@exchangerateapi/mcp-server"],
      "env": { "EXCHANGE_RATE_API_KEY": "era_live_..." }
    }
  }
}
```

**Cursor** (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "exchange-rateapi": {
      "command": "npx",
      "args": ["-y", "@exchangerateapi/mcp-server"],
      "env": { "EXCHANGE_RATE_API_KEY": "era_live_..." }
    }
  }
}
```

**Claude Desktop** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "exchange-rateapi": {
      "command": "npx",
      "args": ["-y", "@exchangerateapi/mcp-server"],
      "env": { "EXCHANGE_RATE_API_KEY": "era_live_..." }
    }
  }
}
```

**Windsurf** (`~/.windsurf/mcp.json`):

```json
{
  "mcpServers": {
    "exchange-rateapi": {
      "command": "npx",
      "args": ["-y", "@exchangerateapi/mcp-server"],
      "env": { "EXCHANGE_RATE_API_KEY": "era_live_..." }
    }
  }
}
```

## Tools

| Tool | Description |
|------|-------------|
| `get_exchange_rate` | Get the current mid-market rate between two currencies |
| `get_historical_rates` | Get historical data for a pair over 1d, 7d, 30d, or 1y |
| `get_rates` | Multi-target rates with date ranges and grouping (day/week/month) |
| `list_currencies` | List all 160+ supported currencies |

## Example Prompts

Once configured, ask your AI assistant:

- "What's the current USD to EUR exchange rate?"
- "Show me GBP/JPY rates for the last 30 days"
- "Convert 5000 USD to EUR, GBP, and JPY"
- "List all supported currencies"
- "What's the monthly average EUR/USD rate for 2026?"

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `EXCHANGE_RATE_API_KEY` | Yes | Your API key from [exchange-rateapi.com](https://exchange-rateapi.com/register/) |
| `EXCHANGE_RATE_BASE_URL` | No | Override API base URL (default: `https://exchange-rateapi.com/api`) |

## Official exchange rates on AllRatesToday

- [Central bank official exchange rates](https://allratestoday.com/central-bank-rates-api/): 138 central banks, each rate with the bank's own publication date
- [Tax authority exchange rates](https://allratestoday.com/tax-authority-rates-api/): 66 tax and customs authorities, including HMRC, the IRS and the US Treasury
- [Customs exchange rates](https://allratestoday.com/customs-exchange-rate-api/): the rates customs authorities use for import valuation
- [Commercial bank exchange rates](https://allratestoday.com/bank-exchange-rate-api/): buy and sell rates from 1,223 banks in 124 countries
- [Download official rates as Excel or CSV](https://allratestoday.com/download-central-bank-rates/)
- [Official exchange rates by country](https://allratestoday.com/blog/official-exchange-rates-by-country/)
- [MCP server for AI agents](https://allratestoday.com/mcp/)
- [API docs](https://allratestoday.com/docs/) · [Free API key](https://allratestoday.com/register/) · [AllRates-Today on GitHub](https://github.com/AllRates-Today) · [central-bank-exchange-rates](https://github.com/AllRates-Today/central-bank-exchange-rates)

## Links

- [API Documentation](https://allratestoday.com/docs/)
- [Get Free API Key](https://exchange-rateapi.com/register/)
- [Dashboard](https://exchange-rateapi.com/dashboard/)
- [GitHub](https://github.com/Exchange-RateAPI/mcp-server)

## License

MIT
