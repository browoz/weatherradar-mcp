# WeatherRadar.ca Remote MCP Server (`ca.weatherradar/canada-weather` v1.1.0)

Public, unauthenticated, read-only **Model Context Protocol (MCP)** server delivering live 1 km Environment Canada Doppler weather radar, Canadian forecasts, **Air Quality Health Index (AQHI) & wildfire smoke guidance**, active warnings, Ontario Bill 118 historical storm logs, and 1840-2026 climate records across **all 844+ Canadian communities and postal codes (FSA)**.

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

## Available Tools (6 Read-Only Tools + 1 Resource)

| Tool | Inputs | What It Returns | Canonical Link |
|---|---|---|---|
| `get_canada_weather_radar` | `city`, `postal_code`, or `lat`/`lon` | Latest 1 km ECCC rain (`RADAR_1KM_RRAI`) & snow (`RADAR_1KM_RSNO`) timestamps (UTC + local), WMS PNG snapshot URLs, active precip summary | `https://weatherradar.ca/{slug}-weather-radar/` |
| `get_canada_weather_forecast` | `city`, `postal_code`, or `lat`/`lon` | Live ECCC conditions, multi-day & 12h hourly forecast (all 844+ Canadian communities), airport runway telemetry, decoded METAR/TAF winter hazards (`FZRA`, `BLSN`, `PL`, `FZFG`, `WHITEOUT`) | `https://weatherradar.ca/live/?city={CODE}` |
| `get_canada_weather_alerts` | `city` (default `"ALL"`), `postal_code`, or `lat`/`lon` | Active Environment Canada warnings, watches, and advisories nationwide or for any Canadian community | `https://weatherradar.ca/alerts/` |
| `get_canada_air_quality` | `city`, `postal_code`, or `lat`/`lon` | Live ECCC Air Quality Health Index (AQHI 1-10+), risk category (`Low`/`Moderate`/`High`/`Very High`), wildfire smoke health advice, and upcoming hourly AQHI forecast | `https://weatherradar.ca/` |
| `get_canada_historical_storm_log` | `city`/`postal_code`/`lat`+`lon` + `date` (`YYYY-MM-DD`) | Archived ECCC daily & hourly airport measurements (snow, rain, snow depth, peak gusts, freezing-rain hours) and Ontario Bill 118 60-day notice deadline | `https://weatherradar.ca/contractor/?airport={CODE}` |
| `get_canada_climate_records` | `city`/`postal_code`/`lat`+`lon` + optional `date_mm_dd` | 1840-2026 stitched climate extremes & decade trends (5 major hubs) plus ECCC LTCE daily temperature and snowfall records across all 30 hubs | `https://weatherradar.ca/monotonic/` |

### Resource
- `weatherradar://hubs` — JSON list of all 30 curated Canadian radar hubs (IATA/ICAO codes, coordinates, provinces, and canonical radar URLs).

---

## All-Canada Location Coverage (v1.1.0)
- **30 Curated Radar Hubs:** Full hub enrichment, airport METAR/TAF decoding, SWOB runway telemetry, and dedicated city radar pages.
- **Canadian Postal Codes & 3-Char FSAs:** Pass `"M5V 3L9"`, `"L4N 5A1"`, or `"L4N"` — only the privacy-safe 3-character FSA neighborhood prefix is geocoded; snaps to curated hubs within 50 km or the exact local ECCC community beyond 50 km.
- **844+ Smaller Canadian Communities:** Direct fallback to Environment Canada `citypageweather-realtime` for towns such as `"Sudbury"`, `"Banff"`, `"Whistler"`, `"Red Deer"`, `"Moncton"`, and `"Yellowknife"`.

---

## Attribution & Disclaimer

> Weather and radar data provided by Environment and Climate Change Canada (Open Government Licence – Canada) and NOAA Aviation Weather Center.

> Informational use only. Not certified for aviation dispatch or life-safety decisions. Always follow official Environment Canada warnings.

**Support:** `dispatch@weatherradar.ca`
