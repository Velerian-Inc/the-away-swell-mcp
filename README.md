# The Away Swell — Remote MCP Server (`com.theawayswell/trips`)

Free, zero-authentication **Streamable HTTP** Model Context Protocol (MCP) server for **true all-in trip math**, all-inclusive beach deals, European gateways, and live event-driven city breaks across **72 US, Caribbean/Mexico, Hawaii, Europe & Arabian Gulf destinations**.

Built and operated by **[Velerian, PBC](https://velerian.ai)** — sister product to **[The Local Swell](https://thelocalswell.com)** (`com.thelocalswell/events`).

## Endpoint & Discovery
- **Remote MCP Endpoint (Streamable HTTP):** `https://theawayswell.com/api/mcp`
- **MCP Server Card (SEP-2127):** `https://theawayswell.com/.well-known/mcp/server-card.json`
- **OpenAPI 3.1 Spec:** `https://theawayswell.com/api/openapi.json`
- **AI Directory (`llms.txt`):** `https://theawayswell.com/llms.txt`
- **Markdown Negotiation:** Send `Accept: text/markdown` to any destination, best-time, or route URL (e.g. `https://theawayswell.com/from/dsm/to/cancun`).

## 7 Read-Only Annotated Tools
1. `discover_trips_from` — Reverse budget-constrained trip finder from any origin IATA airport (filter by total all-in budget, nights, month, region, all-inclusive beach vs. city events, US passport-free, or hurricane-free).
2. `plan_trip_options` — Assembles itemized 10-line true all-in trip packages (flights + carry-on bags + airport transfers + stays + occupancy taxes + resort fees + parking + food + transit + activities) across 4 styles (`Smart Saver`, `Sweet Spot`, `Weekend Sprint`, `Signature`) plus non-rigid per-dimension overrides & shareable `/trip/[code]` links.
3. `get_best_time_to_visit` — 12-month Go-Time Index backed by observed Open-Meteo climate normals, seasonal price multipliers, shoulder sweet spots & hazard advisories.
4. `check_date_shift_savings` — Scans ±7, ±14, and +28 days to catch festival/event hotel surges (SXSW, F1, Mardi Gras, CES, Spring Break) and calculate exact savings.
5. `compare_destinations` — Side-by-side comparison of 2–4 destinations from one origin airport.
6. `compare_group_meetups` — Meet-in-the-middle multi-origin group trip & B2B corporate offsite solver (2–6 airports, flight-time fairness, optional daily per-diem cap).
7. `get_destination_logistics` — Airport rail/rideshare/shuttle/car transfer matrices, "do I need a car?" verdicts, stay zones, visa rules, hidden-fee norms & live verified Local Swell events.

## Quick Connect (Claude, Cursor, VS Code, Windsurf)
```json
{
  "mcpServers": {
    "the-away-swell": {
      "url": "https://theawayswell.com/api/mcp"
    }
  }
}
```
