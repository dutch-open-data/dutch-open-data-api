# Dutch Open Data API

Dutch addresses, traffic, vehicles, weather and water as clean JSON, plus tools that read web pages. Made for AI agents and the people who build them.

You pay a small amount in USDC per call via [x402](https://www.x402.org/). No API key, no account. Not found or an error costs nothing.

- **Homepage with all products and a Try it button:** https://datapercall.com
- **MCP server:** `https://datapercall.com/mcp` (Streamable HTTP)
- **OpenAPI:** https://datapercall.com/openapi.json
- **For language models:** https://datapercall.com/llms.txt
- **x402 discovery:** https://datapercall.com/.well-known/x402

## 23 tools and prices

Prices are per successful call. The 402 response is leading.

### Addresses and property

| MCP tool | HTTP endpoint | Price | What it returns |
|---|---|---|---|
| `dutch_address_geocode` | `/v1/geocode` | $0.002 | WGS84 and RD New coordinates plus the BAG id for a Dutch address |
| `dutch_address_check` | `/v1/adrescheck` | $0.005 | BAG building and unit data and CBS codes for one address |
| `dutch_address_check_batch` | `/v1/adrescheck/batch` | $0.002 per address | Address check for up to 20 addresses (`exact` minimum $0.005 per call) |
| `property_report_netherlands` | `/v1/adresrapport` | $0.02 | BAG data, CBS neighbourhood profile and monument status |
| `dutch_postcode_lookup` | `/v1/postcode/nl` | $0.001 | City, municipality and province for a Dutch postcode |

### Traffic and vehicles

| MCP tool | HTTP endpoint | Price | What it returns |
|---|---|---|---|
| `traffic_jams_netherlands` | `/v1/traffic/incidents/nl` | $0.002 | Live traffic jams, accidents, breakdowns and closures (NDW) |
| `truck_restrictions_netherlands` | `/v1/road-restrictions/nl` | $0.002 | Height, weight, width and length limits for trucks near a place |
| `low_emission_zones_netherlands` | `/v1/emission-zones/nl/check` | $0.002 | Low and zero emission zones at a place |
| `bridge_openings_netherlands` | `/v1/bridge-openings/nl` | $0.001 | Live and planned bridge openings near a place |
| `ev_charging_netherlands` | `/v1/ev-charging/nl/nearby` | $0.002 | EV charging stations near a place |
| `dutch_license_plate_lookup` | `/v1/vehicle/nl` | $0.002 | Vehicle data, MOT history and recalls for a license plate, no owner data |

### Weather and water

| MCP tool | HTTP endpoint | Price | What it returns |
|---|---|---|---|
| `current_weather_netherlands` | `/v1/weather/observations/nl` | $0.005 | Latest KNMI weather observation |
| `rain_nowcast_netherlands` | `/v1/rain/nl/nowcast` | $0.002 | Rain in the next 2 hours, from the KNMI radar |
| `weather_warnings_netherlands` | `/v1/weather/warnings/nl` | $0.001 | KNMI weather warnings: yellow, orange, red |
| `earthquakes_netherlands` | `/v1/earthquakes/nl` | $0.001 | Recent earthquakes, including induced ones in Groningen |
| `water_level_netherlands` | `/v1/water-level/nl` | $0.005 | Latest Rijkswaterstaat water level relative to NAP |
| `water_temperature_netherlands` | `/v1/water-temperature/nl` | $0.002 | Measured water temperature: sea, rivers and lakes |
| `wave_height_netherlands` | `/v1/waves/nl` | $0.002 | Measured wave height on the North Sea |

### Web pages and calendar

| MCP tool | HTTP endpoint | Price | What it returns |
|---|---|---|---|
| `webpage_to_text` | `/v1/web/page-to-text` | $0.002 | Clean text of a public web page |
| `webpage_to_markdown` | `/v1/web/page-to-markdown` | $0.002 | A public web page as Markdown |
| `webpage_metadata_links` | `/v1/web/page-metadata` | $0.001 | Metadata and links of a public web page |
| `sitemap_to_urls` | `/v1/web/sitemap-urls` | $0.001 | All URLs in a website's sitemap |
| `dutch_holidays` | `/v1/holidays/nl` | $0.001 | Public and school holidays by date and region |

Free lists: `/v1/weather/stations/nl`, `/v1/water-level/locations/nl`, `/v1/water-temperature/locations/nl`, `/v1/waves/locations/nl` and `/v1/emission-zones/nl`.

## Connect via MCP

Add `https://datapercall.com/mcp` as a remote MCP server in any MCP client. `initialize` and `tools/list` are free; each `tools/call` is paid with x402. Your agent needs an x402-capable wallet to pay.

## Pay via HTTP (x402)

An unpaid request returns HTTP `402` with the payment requirements:

```bash
curl -i "https://datapercall.com/v1/geocode?q=Dam%201%20Amsterdam"
```

Pay and retry with an x402 client, for example in JavaScript:

```js
import { x402Client, wrapFetchWithPayment } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm/exact/client";

const client = new x402Client();
client.register("eip155:8453", new ExactEvmScheme(signer)); // your wallet, for example a viem account

const pay = wrapFetchWithPayment(fetch, client);
const res = await pay("https://datapercall.com/v1/geocode?q=Dam%201%20Amsterdam");
console.log(await res.json());
```

**Payment:** x402 v2, USDC on Base (`eip155:8453`) and Solana.

## Data sources

Built on Dutch open data from Kadaster (BAG), CBS, KNMI, Rijkswaterstaat, NDW and others. Every response names its source and license. The web page tools return content of the public site you choose; rights stay with its publisher.

## Also listed on

- [Glama](https://glama.ai/mcp/connectors/com.datapercall/dutch-open-data-api)
- [mcpservers.org](https://mcpservers.org/servers/datapercall-com)
- [PayAPI Market](https://payapi.market)

## Contact

Questions or a feature request? Open an issue in this repository or mail hello@datapercall.com.
