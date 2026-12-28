# The Away Swell — Remote MCP Server (`com.theawayswell/trips`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.theawayswell%2Ftrips-0B6E66?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=theawayswell)
[![The Away Swell MCP connector](https://glama.ai/mcp/connectors/com.theawayswell/trips/badges/score.svg)](https://glama.ai/mcp/connectors/com.theawayswell/trips)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=The%20Away%20Swell&connectorUrl=https%3A%2F%2Ftheawayswell.com%2Fapi%2Fmcp)

Free, zero-authentication **Streamable HTTP** Model Context Protocol (MCP) server for **true all-in trip math**, all-inclusive beach deals, European gateways, multi-city rail/open-jaw itineraries, and live event-driven city breaks across **72 US, Caribbean/Mexico, Hawaii, Europe & Arabian Gulf destinations**.

Built and operated by **[Velerian, PBC](https://velerian.ai)** — sister product to **[The Local Swell](https://thelocalswell.com)** (`com.thelocalswell/events`).

## Endpoint & Discovery
- **Remote MCP Endpoint (Streamable HTTP):** `https://theawayswell.com/api/mcp`
- **MCP Server Card (SEP-2127):** `https://theawayswell.com/.well-known/mcp/server-card.json`
- **OpenAPI 3.1 Spec (ChatGPT Custom GPT Actions):** `https://theawayswell.com/api/openapi.json`
- **AI Directory (`llms.txt`):** `https://theawayswell.com/llms.txt`
- **Original Open Data Studies:** `https://theawayswell.com/studies`
- **Markdown Negotiation:** Send `Accept: text/markdown` to any destination, comparison (`/compare/cancun-vs-punta-cana`), monthly guide (`/best-in/february`), data study, or route URL (`https://theawayswell.com/from/ord/to/cancun`).

## 8 Read-Only Annotated Tools
1. `discover_trips_from` — Reverse budget-constrained trip finder from any origin IATA airport (filter by total all-in budget, nights, month, region, all-inclusive beach vs. city events, US passport-free, or hurricane-free).
2. `plan_trip_options` — Assembles itemized 10-line true all-in trip packages (flights + carry-on bags + airport transfers + stays + occupancy taxes + resort fees + parking + food + transit + activities) across 4 styles (`Smart Saver`, `Sweet Spot`, `Weekend Sprint`, `Signature`), live LiteAPI verified hotels, live US State Dept advisories, pre-formatted Markdown booking cards & shareable `/trip/[code]` links.
3. `get_best_time_to_visit` — 12-month Go-Time Index backed by observed Open-Meteo climate normals, seasonal price multipliers, shoulder sweet spots & hazard advisories.
4. `check_date_shift_savings` — Scans ±7, ±14, and +28 days around target travel dates to detect festival/event hotel surges (SXSW, F1, Mardi Gras, CES, Spring Break) and calculate exact savings from shifting dates.
5. `compare_destinations` — Side-by-side comparison of 2–4 destinations from one origin airport with live US State Dept advisories and an auto-generated shareable `/compare/[code]` group voting link.
6. `compare_group_meetups` — Meet-in-the-middle multi-origin group trip solver for 2–6 departure airports (including B2B corporate per-diem compliance mode).
7. `get_destination_logistics` — Deep ground-truth destination logistics: airport transfers, "do I need a car?" verdict, stay zones, hidden hotel tax/resort/parking fee norms, visa/passport rules & live Local Swell events.
8. `plan_multi_city_trip` — Builds 2–3 stop multi-city itineraries (e.g., London → Paris → Rome via Eurostar, San Juan → St. Thomas, Cancún → Cozumel ferry) with open-jaw airfare, rail/ferry math & per-stop stays.

## Quick Connect (Claude, Cursor, VS Code & ChatGPT)

### Claude Desktop / Cursor / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "theawayswell": {
      "type": "http",
      "url": "https://theawayswell.com/api/mcp"
    }
  }
}
```

### ChatGPT Custom GPT Action
Import schema URL directly in ChatGPT GPT Builder → **Create new action** → **Import from URL**:
`https://theawayswell.com/api/openapi.json` (Authentication: **None**).

## Live Data Sources & Governance
- **Flights:** US DOT Consumer Airfare Report (DB1B) + US DOT T-100 Nonstops + Travelpayouts Live Market Fares
- **Hotels & All-Inclusive Resorts:** LiteAPI (Nuitée) verified supplier medians across 72 destinations
- **Weather:** Open-Meteo Historical Climate Archive (multi-year observed normals)
- **Safety & FX:** Live US State Department Travel Advisories + live USD FX rates
- **Local Events:** Live verified events synced from [The Local Swell](https://thelocalswell.com) across 42 metros
- **Deterministic Rules (`T01–T06`):** Exact 10-line ledger sum verification, automatic All-Inclusive meal deduplication (`T04`), and strict freshness labeling.

## Inspect & Test Online (Glama MCP Inspector)

Browse all 8 tool schemas, check endpoint health & Tool Definition Quality Score (Grade A), or test live queries in your browser via **[Glama MCP Connector & Inspector](https://glama.ai/mcp/connectors/com.theawayswell/trips)**.
