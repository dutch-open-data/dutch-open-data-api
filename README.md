# Dutch Open Data API

Pay-per-call Dutch open data for AI agents and developers. No account, no API key: pay a fraction of a cent in USDC per call via [x402](https://www.x402.org/), or use the remote MCP server.

- **Homepage:** https://datapercall.com
- **MCP server:** `https://datapercall.com/mcp` (Streamable HTTP)
- **OpenAPI:** https://datapercall.com/openapi.json
- **x402 discovery:** https://datapercall.com/.well-known/x402

## Tools and prices

| MCP tool | HTTP endpoint | Price | What it returns |
|---|---|---|---|
| `dutch_address_geocode` | `/v1/geocode` | $0.002 | WGS84 and RD New coordinates plus the BAG id for a Dutch address |
| `dutch_address_check` | `/v1/adrescheck` | $0.005 | BAG building and unit data and CBS codes for one address |
| `dutch_address_check_batch` | `/v1/adrescheck/batch` | $0.002 per address (up to 20, minimum $0.005) | Batch version of the address check |
| `property_report_netherlands` | `/v1/adresrapport` | $0.02 | Property report: BAG data, CBS neighbourhood profile, monument status |
| `current_weather_netherlands` | `/v1/weather/observations/nl` | $0.005 | Latest KNMI weather observation (refreshed every 10 minutes) |
| `water_level_netherlands` | `/v1/water-level/nl` | $0.005 | Latest Rijkswaterstaat water level relative to NAP |

Free: `/v1/weather/stations/nl` (KNMI stations) and `/v1/water-level/locations/nl` (gauges). No-match results are not charged.

## Connect via MCP

Add `https://datapercall.com/mcp` as a remote MCP server in any MCP client. `initialize` and `tools/list` are free; each `tools/call` is paid with x402. Your agent needs an x402-capable wallet to pay.

## Pay via HTTP (x402)

An unpaid request returns HTTP `402` with the payment requirements. Pay and retry with an x402 client.

```bash
curl -i "https://datapercall.com/v1/geocode?q=Damrak%201%20Amsterdam"
# -> 402 Payment Required, with x402 v2 requirements
```

**Payment:** x402 v2, USDC on Base (`eip155:8453`) and Solana.

## Data sources

Built on Dutch government open data: BAG (Kadaster), CBS, KNMI and Rijkswaterstaat. All rights to the source data remain with their publishers.

## Also listed on

- [Glama](https://glama.ai/mcp/connectors/com.datapercall/dutch-open-data-api)
- [mcpservers.org](https://mcpservers.org/servers/datapercall-com)
- [PayAPI Market](https://payapi.market)

## Contact

Questions or a feature request? Open an issue in this repository.
