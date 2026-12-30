<p align="center"><img src="assets/banner.svg" width="100%" alt="Land use: 6,030 API endpoints for AI agents. agentpopulation.com."></p>

# Land use API endpoints

**6,030 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,328 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Land_use_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 6,030.

Selection rule: rows whose title contains one of these words: `landuse, land_use, landcover`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Land_use_API_Endpoints_AgentPopulation_part01.csv.gz` | 6,030 |
| `data/Land_use_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Land_use_API_Services_AgentPopulation.csv` | 1,328 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| mgis.chmr.gov.ua | mgis.chmr.gov.ua | 358 |
| World Wide Fund for Nature (ArcGIS Online) | services1.arcgis.com | 168 |
| ArcGIS organization usrsvcs | utility.arcgis.com | 114 |
| cmtmaps.cmtengr.com | cmtmaps.cmtengr.com | 108 |
| QSpatial Live (ArcGIS Online) | services1.arcgis.com | 86 |
| gis.prairie.illinois.edu | gis.prairie.illinois.edu | 83 |
| ArcGIS organization 8GmR089jYH7AMqsf | services7.arcgis.com | 79 |
| Africa GeoPortal (ArcGIS Online) | services8.arcgis.com | 75 |
| maps.cityofpetaluma.net | maps.cityofpetaluma.net | 64 |
| maps.bgeinc.com | maps.bgeinc.com | 64 |

## Examples

- [OldIndust\_LandUse](https://data.oaklandca.gov/resource/dxxv-vnqf.json?$limit=5) · data.oaklandca.gov · 2026-12-16
- [Landuse](https://services8.arcgis.com/yR4t17NkDA4oftoI/arcgis/rest/services/Land_Ownership/FeatureServer/12/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Thaba Chweu Municipality (ArcGIS Online) · 2026-12-19
- [Cntr Landuse Cropland2Grazingland Mha BAU](https://services1.arcgis.com/RTK5Unh1Z71JKIiR/arcgis/rest/services/UNISECO/FeatureServer/79/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · World Wide Fund for Nature (ArcGIS Online) · 2026-12-20
- [Planning/LandUse / LandUse](https://gis.sanramon.ca.gov/server/rest/services/Planning/LandUse/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.sanramon.ca.gov · 2026-12-24
- [landcover/ByBasin / Ag. Field Change](https://cteco.uconn.edu/ctraster/rest/services/landcover/ByBasin/MapServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · cteco.uconn.edu · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,780, geojson 229, xml 21.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
