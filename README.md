<p align="center"><img src="assets/banner.svg" width="100%" alt="Ireland: 16,282 API endpoints for AI agents. agentpopulation.com."></p>

# Ireland API endpoints

**16,282 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 112 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Ireland_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 16,282.

Selection rule: rows where `country` is `IE` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Ireland_API_Endpoints_AgentPopulation_part01.csv.gz` | 16,282 |
| `data/Ireland_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Ireland_API_Services_AgentPopulation.csv` | 112 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| University College Cork (ArcGIS Online) | services.arcgis.com | 3,722 |
| University College Dublin (ArcGIS Online) | services-eu1.arcgis.com | 3,398 |
| Meath County Council (ArcGIS Online) | services-eu1.arcgis.com | 1,177 |
| Spatial Dynamics Lab University College Dublin (ArcGIS Online) | services-eu1.arcgis.com | 932 |
| Maynooth University (ArcGIS Online) | services.arcgis.com | 764 |
| Wexford County Council EU (ArcGIS Online) | services-eu1.arcgis.com | 574 |
| County Donegal Maps (ArcGIS Online) | services2.arcgis.com | 514 |
| Dublin City University (ArcGIS Online) | services8.arcgis.com | 455 |
| Galway City Council (ArcGIS Online) | services-eu1.arcgis.com | 329 |
| Dun Laoghaire Rathdown County Council (ArcGIS Online) | services.arcgis.com | 247 |

## Examples

- [Irish State Administration Database](https://isad.ie/fetch_data.php?format=csv&type=events) · isad.ie · 2026-12-25
- [jjh](https://services-eu1.arcgis.com/d6WajiXkixlJUEtR/arcgis/rest/services/jjh/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University College Dublin (ArcGIS Online) · 2026-12-17
- [Intersection RhdwithinDofRivers](https://services.arcgis.com/7vyJMxlH6ODgjFtB/arcgis/rest/services/Intersection1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · University College Cork (ArcGIS Online) · 2026-12-17
- [Census 1926 County Boundaries (Irish Free State) (ITM)](https://services-eu1.arcgis.com/BuS9rtTsYEV5C0xh/arcgis/rest/services/Census_1926_County_ITM/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Central Statistics Office (ArcGIS Online) · 2026-12-19
- [DE Nursery Schools 2018 - 2019](https://services1.arcgis.com/FGUXPreBedGXDRFM/arcgis/rest/services/AGOL_IEF_Schools_2021_2022/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NIHE (ArcGIS Online) · 2026-12-19

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 16,240, csv 25, geojson 13, xml 4.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
