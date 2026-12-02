# WeatherRadar.ca Remote MCP Server (`ca.weatherradar/canada-weather` v2.5.0)

Public, unauthenticated, read-only **Model Context Protocol (MCP)** server delivering Canada's unified Weather & Water Intelligence across **all 844+ Environment Canada communities, 2,627 active river gauges, and Canadian postal FSAs**: live 1 km Doppler radar, forecasts, AQHI wildfire smoke, active warnings, Ontario Bill 118 storm logs, 1840–2026 climate records, real-time river levels & HYDAT historical percentiles, AAFC monthly drought monitoring, co-located Ontario PWQMN / DataStream water quality, and Ontario PGMN Mann-Kendall aquifer trends.

- **Remote MCP Endpoint:** `https://weatherradar.ca/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0, MCP `2025-11-25` / `2025-06-18` / `2025-03-26`)
- **Authentication:** None required (stateless, read-only, zero PII/PHI stored; postal codes truncated to 3-character FSA)
- **Live Website:** [https://weatherradar.ca](https://weatherradar.ca/)
- **National Water Pulse:** [https://weatherradar.ca/water/](https://weatherradar.ca/water/)
- **Bill C-241 Flood & Drought Tracker:** [https://weatherradar.ca/bill-c241-canada-water-tracker/](https://weatherradar.ca/bill-c241-canada-water-tracker/)
- **Ontario Aquifer Atlas:** [https://weatherradar.ca/groundwater/ontario/](https://weatherradar.ca/groundwater/ontario/)
- **Property Weather & Water Risk Report:** [https://weatherradar.ca/reports/water-risk/](https://weatherradar.ca/reports/water-risk/)
- **AI Discovery:** [https://weatherradar.ca/llms.txt](https://weatherradar.ca/llms.txt)
- **Privacy Policy:** [https://weatherradar.ca/privacy/](https://weatherradar.ca/privacy/)
- **Terms & Attribution:** [https://weatherradar.ca/terms/](https://weatherradar.ca/terms/)

---

## Quick Connect

### Claude / Cursor / Windsurf / Perplexity / Generic Streamable HTTP MCP Client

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

## Available Tools (11 Read-Only Tools + 1 Resource)

### Weather, Radar, Air Quality & Climate (6 Tools)

| Tool | Inputs | What It Returns | Canonical Link |
|---|---|---|---|
| `get_canada_weather_radar` | `city`, `postal_code`, or `lat`/`lon` | Latest 1 km ECCC rain (`RADAR_1KM_RRAI`) & snow (`RADAR_1KM_RSNO`) timestamps (UTC + local), WMS PNG snapshot URLs, active precip summary | `https://weatherradar.ca/{slug}-weather-radar/` |
| `get_canada_weather_forecast` | `city`, `postal_code`, or `lat`/`lon` | Live ECCC conditions, multi-day & 12h hourly forecast (all 844+ Canadian communities), airport runway telemetry, decoded METAR/TAF winter hazards (`FZRA`, `BLSN`, `PL`, `FZFG`, `WHITEOUT`) | `https://weatherradar.ca/live/?city={CODE}` |
| `get_canada_weather_alerts` | `city` (default `"ALL"`), `postal_code`, or `lat`/`lon` | Active Environment Canada warnings, watches, and advisories nationwide or for any Canadian community | `https://weatherradar.ca/alerts/` |
| `get_canada_air_quality` | `city`, `postal_code`, or `lat`/`lon` | Live ECCC Air Quality Health Index (AQHI 1–10+), risk category (`Low`/`Moderate`/`High`/`Very High`), wildfire smoke health advice, and upcoming hourly AQHI forecast | `https://weatherradar.ca/` |
| `get_canada_historical_storm_log` | `city`/`postal_code`/`lat`+`lon` + `date` (`YYYY-MM-DD`) | Archived ECCC daily & hourly airport measurements (snow, rain, snow depth, peak gusts, freezing-rain hours) and Ontario Bill 118 60-day notice deadline | `https://weatherradar.ca/contractor/?airport={CODE}` |
| `get_canada_climate_records` | `city`/`postal_code`/`lat`+`lon` + optional `date_mm_dd` | 1840–2026 stitched climate extremes & decade trends (5 major hubs) plus ECCC LTCE daily temperature and snowfall records across all 30 hubs | `https://weatherradar.ca/monotonic/` |

### Canadian Hydrology, Drought, Water Quality & Aquifers (5 Tools)

| Tool | Inputs | What It Returns | Canonical Link |
|---|---|---|---|
| `get_canada_river_levels` | `city`/`postal_code`/`lat`+`lon`, optional `station_number`, `radius_km`, `limit` | Live ECCC Water Survey of Canada river levels (m), discharge (m³/s), trend, ice/backwater flags, and deterministic 366-day HYDAT percentiles across 2,627 active gauges (2,478 with >=10-year curves) | `https://weatherradar.ca/water/` |
| `get_canada_drought_status` | `city`, `postal_code`, or `lat`/`lon` | Latest Agriculture and Agri-Food Canada (AAFC) Canadian Drought Monitor class (`NONE`, `D0` Abnormally Dry through `D4` Exceptional Drought), recurrence interval, and official monthly release date | `https://weatherradar.ca/water/` |
| `get_watershed_risk_brief` | `city`/`postal_code`/`lat`+`lon`, optional `station_number` | Unified deterministic weather + watershed brief combining active ECCC weather alerts and forecast precipitation with nearest real-time river gauge percentile/trend and AAFC drought tier | `https://weatherradar.ca/water/` |
| `get_water_quality_near_gauge` | `city`/`postal_code`/`lat`+`lon`, optional `station_number`, `radius_km` | Co-located river flow + water quality pairing nearest ECCC hydrometric gauge with Ontario PWQMN chemistry (462 active sites, CCME/PWQO guideline flags for chloride, phosphorus, nitrate, pH, metals) and DataStream OData v4 adapter with DOI & CC-BY 4.0 attribution | `https://weatherradar.ca/water/` |
| `get_ontario_groundwater_trend` | `city`/`postal_code`/`lat`+`lon`, optional `watershed_slug`, `radius_km` | Deterministic 2001–2025 Ontario PGMN aquifer trend analysis across 428 wells (Mann-Kendall p-value, Sen's slope in m/decade, seasonal minimum elevation, well chemistry, `DECLINING`/`STABLE`/`RECOVERING`) plus NRCan GIN cross-provincial fallback | `https://weatherradar.ca/groundwater/ontario/` |

### Resource
- `weatherradar://hubs` — JSON list of all 30 curated Canadian radar hubs (IATA/ICAO codes, coordinates, provinces, and canonical radar URLs).

---

## All-Canada Location Coverage (v2.5.0)
- **30 Curated Radar Hubs & 60 Priority River Portals:** Full hub enrichment, METAR/TAF decoding, SWOB runway telemetry, Chart.js `P10–P90` seasonal river hydrographs, and dedicated city radar pages.
- **2,627 Active Real-Time Canadian River Gauges:** Tagged across all official Water Survey of Canada transboundary drainage basins with `2,478` HYDAT historical percentile curves (`>= 10` years of record).
- **Zero-PII Canadian Postal Codes & 3-Char FSAs:** Pass `"M5V 3L9"`, `"L4N 5A1"`, or `"L4N"` — only the privacy-safe 3-character FSA neighborhood prefix is geocoded; full postal suffixes are never logged or echoed.
- **844+ Smaller Canadian Communities:** Direct fallback to Environment Canada `citypageweather-realtime` for towns such as `"Sudbury"`, `"Banff"`, `"Whistler"`, `"Red Deer"`, `"Moncton"`, and `"Yellowknife"`.

---

## Attribution & Official Warning Disclaimer

> Weather, radar, and hydrometric data provided by Environment and Climate Change Canada (Water Survey of Canada, HYDAT, GeoMet, Open Government Licence – Canada), Agriculture and Agri-Food Canada (Canadian Drought Monitor, OGL – Canada), Ontario MECP (PWQMN & PGMN, Open Government Licence – Ontario), Natural Resources Canada (GIN & CWFIS), DataStream (CC-BY 4.0), Parliament of Canada LEGISinfo, and NOAA Aviation Weather Center.

> Informational use only. WeatherRadar.ca does not issue official flood or weather warnings and is not certified for aviation dispatch or life-safety decisions. Official flood warnings in Canada are issued exclusively by provincial flood forecast centres, territorial emergency authorities, and Ontario Conservation Authorities. Always follow official Environment Canada and provincial warnings.

**Support:** `dispatch@weatherradar.ca`
