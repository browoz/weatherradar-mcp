# WeatherRadar.ca Remote MCP Server (`ca.weatherradar/canada-weather`)

Public, unauthenticated, read-only **Model Context Protocol (MCP)** server delivering live 1 km Environment Canada Doppler weather radar, Canadian forecasts, active warnings, Ontario Bill 118 historical storm logs, and 1840-2026 climate records across 30 Canadian cities.

- **Remote MCP Endpoint:** `https://weatherradar.ca/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0, MCP `2025-11-25` / `2025-03-26`)
- **Authentication:** None required (stateless, read-only, zero PII/PHI stored)
- **Live Website:** [https://weatherradar.ca](https://weatherradar.ca/)
- **AI Discovery:** [https://weatherradar.ca/llms.txt](https://weatherradar.ca/llms.txt)
- **Privacy Policy:** [https://weatherradar.ca/privacy/](https://weatherradar.ca/privacy/)
- **Terms & Attribution:** [https://weatherradar.ca/terms/](https://weatherradar.ca/terms/)

---

## Quick Connect

### Claude / Cursor / Windsurf / Generic Streamable HTTP MCP Client

```json
{
  "mcpServers": {
    "weatherradar-canada": {
      "type": "streamable-http",
      "url": "https://weatherradar.ca/mcp"
    }
  }
}
```

### MCP Inspector (Local Verification)

```bash
npx @modelcontextprotocol/inspector https://weatherradar.ca/mcp
```

---

## Available Tools (5 Read-Only Tools + 1 Resource)

| Tool | Inputs | What It Returns | Canonical Link |
|---|---|---|---|
| `get_canada_weather_radar` | `city` or `lat`/`lon` | Latest 1 km ECCC rain (`RADAR_1KM_RRAI`) & snow (`RADAR_1KM_RSNO`) frame timestamps (UTC + local), WMS PNG snapshot URLs, active precip summary | `https://weatherradar.ca/{slug}-weather-radar/` |
| `get_canada_weather_forecast` | `city` or `lat`/`lon` | Live ECCC conditions, multi-day & 12h hourly forecast, airport SWOB runway telemetry, decoded METAR/TAF winter hazards (`FZRA`, `BLSN`, `PL`, `FZFG`, `WHITEOUT`) | `https://weatherradar.ca/live/?city={CODE}` |
| `get_canada_weather_alerts` | `city` (default `"ALL"`) or `lat`/`lon` | Active Environment Canada warnings, watches, and advisories nationwide or for a specific city | `https://weatherradar.ca/alerts/` |
| `get_canada_historical_storm_log` | `city` (or `lat`/`lon`) + `date` (`YYYY-MM-DD`) | Archived ECCC daily & hourly airport measurements (snow, rain, snow depth, peak gusts, freezing-rain hours) and Ontario Bill 118 60-day notice deadline | `https://weatherradar.ca/contractor/?airport={CODE}` |
| `get_canada_climate_records` | `city` (or `lat`/`lon`) + optional `date_mm_dd` | 1840-2026 stitched climate extremes & decade trends (5 major hubs) plus ECCC LTCE daily temperature and snowfall records for all 30 hubs | `https://weatherradar.ca/monotonic/` |

### Resource
- `weatherradar://hubs` — JSON list of all 30 supported Canadian radar hubs (IATA/ICAO codes, coordinates, provinces, and canonical radar URLs).

---

## Smart Canadian Location Matching
Accepts diacritic-folded city names (`"Montreal"`, `"Quebec"`, `"St Johns"`), slugs (`"quebec-city"`), IATA codes (`"YYZ"`), ICAO codes (`"CYOW"`), common aliases (`"GTA"`, `"KW"`, `"National Capital"`), or `{ "lat": 44.39, "lon": -79.69 }` snapped to the nearest of 30 Canadian radar hubs.

---

## Attribution & Disclaimer

> Weather and radar data provided by Environment and Climate Change Canada (Open Government Licence – Canada) and NOAA Aviation Weather Center.

> Informational use only. Not certified for aviation dispatch or life-safety decisions. Always follow official Environment Canada warnings.

**Support:** `dispatch@weatherradar.ca`
