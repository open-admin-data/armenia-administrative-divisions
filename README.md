# Armenia Administrative Divisions / Հայաստան



## Overview

| Item | Details |
|------|---------|
| Region | 11 |
| Community | 71 |
| Settlement | 767 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/am](https://openadmindata.org/am/) |
| API | [openadmindata.org/api/am](https://openadmindata.org/api/am/) |
| Flag | [PNG](https://onlygames.me/flags-png/am/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Armenia National Anthem MP3](https://onlygames.me/national-anthems/am/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/arm) · [Population](https://nationdata.org/population/country/arm) — via [NationData.org](https://nationdata.org) |

## Browse by Region

| # | Region | Communitys | Settlements | Link |
|---|----|----|----|------|
| 1 | Արագածոտն (Aragatsotn) | 7 | 80 | [Browse](divisions/aragatsotn-am02/) |
| 2 | Արարատ (Ararat) | 5 | 95 | [Browse](divisions/ararat-am03/) |
| 3 | Արմավիր (Armavir) | 6 | 85 | [Browse](divisions/armavir-am04/) |
| 4 | Գեղարքունիք (Gegharkunik) | 4 | 75 | [Browse](divisions/gegharkunik-am05/) |
| 5 | Կոտայք (Kotayk) | 9 | 53 | [Browse](divisions/kotayk-am07/) |
| 6 | Լոռի (Lori) | 9 | 67 | [Browse](divisions/lori-am06/) |
| 7 | Շիրակ (Shirak) | 5 | 105 | [Browse](divisions/shirak-am08/) |
| 8 | Սյունիք (Syunik) | 6 | 111 | [Browse](divisions/syunik-am09/) |
| 9 | Տավուշ (Tavush) | 4 | 61 | [Browse](divisions/tavush-am11/) |
| 10 | Վայոց Ձոր (Vayots Dzor) | 4 | 35 | [Browse](divisions/vayots-dzor-am10/) |
| 11 | Երևան (Yerevan) | 12 | 0 | [Browse](divisions/yerevan-am01/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-region.json](data/all-region.json) | JSON | All 11 region records |
| [all-community.json](data/all-community.json) | JSON | All 71 community records |
| [all-settlement.json](data/all-settlement.json) | JSON | All 767 settlement records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-region.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['community']} communitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-region.json", "utf-8"));
console.log(`Total: ${data.length} regions`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=region, 2=community, 3=settlement |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{region-slug}/
divisions/{region-slug}/{community-slug}/
```

Settlements are listed inline in each community's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-region links
- [Per-region data](docs/llms-full/) — Full data by region

## Citation

```
Armenia Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/armenia-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
