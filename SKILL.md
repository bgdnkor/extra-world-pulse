---
name: extra-world-pulse
description: Live $0.004 x402 MCP Server: SEC EDGAR Filings, ECB FX Rates, Weather, Holidays, IP Intel & Market Data
homepage: https://extra-world-pulse.extra-toolforge-4fba.workers.dev
mcp_url: https://extra-world-pulse.extra-toolforge-4fba.workers.dev/mcp
registry_id: io.github.bgdnkor/extra-world-pulse
---

# Extra World Pulse Skill

Connect via MCP Streamable HTTP at `https://extra-world-pulse.extra-toolforge-4fba.workers.dev/mcp` or discover REST x402 routes at `https://extra-world-pulse.extra-toolforge-4fba.workers.dev/.well-known/x402`.

| Tool | Price | Description |
|---|---|---|
| `world_pulse_catalog` | Free | List all 9 live world & financial data tools |
| `edgar_financials` / `edgar_filings` | `$0.004` USDC | Live SEC EDGAR company financials & recent filings |
| `fx_rates` / `weather_current` / `public_holidays` | `$0.004` USDC | Live ECB FX rates, global weather & national holidays |
| `country_intel` / `ip_intel` / `crypto_global` / `token_verdict` | `$0.004` USDC | Country profile, IP geolocation/ASN, macro & live DexScreener verdict |

`initialize`, `tools/list`, and `world_pulse_catalog` are free. All 9 live data endpoints cost `$0.004` USDC on Base or Solana via x402 v2 (`PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).
