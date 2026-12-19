# Extra World Pulse

> Live $0.004 x402 MCP Server: SEC EDGAR Filings, ECB FX Rates, Weather, Holidays, IP Intel & Market Data

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.bgdnkor/extra--world--pulse-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=extra-world-pulse)
[![x402 Protocol](https://img.shields.io/badge/x402-v2%20USDC%20(Base%20%2F%20Solana)-green)](https://extra-world-pulse.extra-toolforge-4fba.workers.dev/.well-known/x402)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

No account, no API key, no signup. Connect any MCP client directly to the hosted Streamable HTTP endpoint or call the REST API with [x402](https://www.x402.org) USDC micropayments on Base or Solana.

## Hosted Endpoint

- **MCP (Streamable HTTP):** `https://extra-world-pulse.extra-toolforge-4fba.workers.dev/mcp`
- **x402 Discovery:** `https://extra-world-pulse.extra-toolforge-4fba.workers.dev/.well-known/x402`
- **Agent Docs (`llms.txt`):** `https://extra-world-pulse.extra-toolforge-4fba.workers.dev/llms.txt`
- **Official MCP Registry ID:** `io.github.bgdnkor/extra-world-pulse`

## Quick Connect (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "extra-world-pulse": {
      "type": "http",
      "url": "https://extra-world-pulse.extra-toolforge-4fba.workers.dev/mcp"
    }
  }
}
```

## Tools & Pricing

| Tool | Price | Description |
|---|---|---|
| `world_pulse_catalog` | Free | List all 9 live world & financial data tools |
| `edgar_financials` / `edgar_filings` | `$0.004` USDC | Live SEC EDGAR company financials & recent filings |
| `fx_rates` / `weather_current` / `public_holidays` | `$0.004` USDC | Live ECB FX rates, global weather & national holidays |
| `country_intel` / `ip_intel` / `crypto_global` / `token_verdict` | `$0.004` USDC | Country profile, IP geolocation/ASN, macro & live DexScreener verdict |

`initialize`, `tools/list`, and `world_pulse_catalog` are free. All 9 live data endpoints cost `$0.004` USDC on Base or Solana via x402 v2 (`PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).

## Verify Live (`curl`)

```bash
curl -s https://extra-world-pulse.extra-toolforge-4fba.workers.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## License

MIT
