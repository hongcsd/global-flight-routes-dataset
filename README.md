# Global Aviation Hubs & Great-Circle Flight Routes Dataset (199 Cities)

A clean, UTF-8, CC BY 4.0 dataset of **199 global aviation hub cities** (with IATA airport codes, countries, regions, WGS84 decimal latitude/longitude coordinates, and Chinese city names) plus **190 precomputed inter-hub great-circle flight routes** across 20 major global hubs.

Originally compiled and maintained for interactive 3D globe great-circle flight path visualization in [AnimCut 3D Map Animation Maker](https://animcut.com/3d-map-animation-maker).

## Files Included

### 1. `cities_199_global_hubs.csv` (199 rows)
| Column | Type | Description |
| :--- | :--- | :--- |
| `city_name` | string | Standard English city name (e.g., `New York`, `Tokyo`) |
| `iata_code` | string | Primary 3-letter IATA airport code (e.g., `JFK`, `NRT`, `LHR`) |
| `country` | string | Country or territory name |
| `region` | string | Macro region (`Americas`, `Europe`, `Asia`, `Middle East & Africa`, `Oceania`) |
| `latitude` | float | Decimal latitude in degrees (WGS84, north positive) |
| `longitude` | float | Decimal longitude in degrees (WGS84, east positive) |
| `name_zh` | string | Simplified Chinese city name |

### 2. `great_circle_routes_190_pairs.csv` (190 rows)
All unique unordered pairs among 20 major global hubs (`New York`, `London`, `Tokyo`, `Shanghai`, `Paris`, `Dubai`, `Singapore`, `Los Angeles`, `San Francisco`, `Sydney`, `Frankfurt`, `Amsterdam`, `Seoul`, `Hong Kong`, `Istanbul`, `São Paulo`, `Toronto`, `Bangkok`, `Delhi`, `Johannesburg`).

| Column | Type | Description |
| :--- | :--- | :--- |
| `origin_city` / `dest_city` | string | Endpoint city names |
| `origin_iata` / `dest_iata` | string | Endpoint primary IATA airport codes |
| `origin_country` / `dest_country` | string | Endpoint countries |
| `origin_region` / `dest_region` | string | Endpoint macro regions |
| `great_circle_km` | float | Spherical great-circle distance in kilometers |
| `great_circle_mi` | float | Spherical great-circle distance in statute miles |
| `great_circle_nm` | float | Spherical great-circle distance in nautical miles |
| `est_cruise_hours` | float | Indicative commercial flight duration (`great_circle_km / 880 + 0.5h`) |

## Methodology

- Great-circle distances are computed via the spherical Haversine formula using the IUGG mean Earth radius `R = 6,371.0088 km`, matching `d3-geo`'s `geoDistance(p1, p2) * 6371.0088`.
- Indicative cruise durations assume an average ground speed of `880 km/h` plus `0.5 hours` for taxi, climb, and approach. Actual airline block times vary with jet streams, airspace routing, and aircraft type.
- Coordinates are rounded to 2 decimal places (~1.1 km precision at the equator), suitable for cartography, educational maps, travel data visualization, and globe route animations.

## Interactive Visualization

Animate any 2-stop or 3-stop great-circle flight path across all 199 cities directly in the browser (1080p MP4 export, no sign-up):
- https://animcut.com/3d-map-animation-maker

## License

This dataset is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. See [LICENSE](./LICENSE).
