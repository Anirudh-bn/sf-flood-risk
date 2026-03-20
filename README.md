# SF Flood & Sea Level Rise Risk Analysis

**Tools:** QGIS 4.0 | **Data:** FEMA NFHL, USGS 3DEP LiDAR, DataSF | **Year:** 2026  
**Author:** Anirudh BN

---

## Overview

This project maps flood risk and sea level rise vulnerability across San Francisco's 41 neighbourhoods using FEMA flood zone data overlaid with 1-metre LiDAR elevation data. The central question: **which SF neighbourhoods face the greatest exposure to current flood risk and future sea level rise?**

Flood risk is assessed using FEMA's National Flood Hazard Layer (NFHL), which designates high-risk zones including Zone AE (1% annual chance flood), Zone VE (coastal high hazard), and Zone AO (shallow flooding). Sea level vulnerability is derived from a USGS 3DEP 1-metre Digital Elevation Model, with land at or below **3 metres** elevation identified as vulnerable — a threshold consistent with IPCC projections of 0.5–1m sea level rise by 2100 plus 1–2m storm surge.

![SF Flood Risk Map](outputs/sf-flood-risk-map.png)

---

## Key Findings

- **Treasure Island** has the highest flood exposure at **25.2%** of land area in FEMA flood zones — expected given its status as flat, reclaimed bay fill at sea level.
- **Seacliff** (10.8%), **Mission Bay** (8.7%), and **Bayview Hunters Point** (7.3%) are the highest-risk mainland neighbourhoods.
- The eastern waterfront — Mission Bay, Financial District/South Beach, and Potrero Hill — sits on reclaimed bay fill at or below 3m elevation, creating double exposure to both current flood risk and future sea level rise.
- SF's western and central hillside neighbourhoods (Twin Peaks, Noe Valley, Castro) show zero FEMA flood zone exposure, reflecting their elevated terrain.
- The hillshade analysis clearly reveals the topographic contrast between SF's hilly interior and the flat eastern waterfront where flood risk concentrates.

---

## Data Sources

| Dataset | Source | Format |
|---|---|---|
| FEMA FIRM Flood Hazards (Coastal) | [DataSF](https://data.sfgov.org) | Shapefile |
| USGS 3DEP 1-Metre LiDAR DEM | [USGS National Map](https://apps.nationalmap.gov/downloader) | GeoTIFF |
| SF Analysis Neighbourhoods | Reprojected from Project 1 | Shapefile |

All data downloaded March 2026. All layers reprojected to **EPSG:7131 (NAD83(2011) / San Francisco CS13)** for accurate area measurement.

---

## Methodology

### Step 1 — Data preparation
FEMA flood zone shapefile downloaded from DataSF and reprojected from WGS84 (EPSG:4326) to EPSG:7131 using `ogr2ogr`. Three USGS 1-metre LiDAR DEM tiles (CA_SanFrancisco_B23) were merged using QGIS Raster → Miscellaneous → Merge, then clipped and reprojected to EPSG:7131 using Raster → Extraction → Clip Raster by Mask Layer with the SF neighbourhood boundary as mask.

### Step 2 — Hillshade generation
A hillshade was generated from the clipped DEM using Raster → Analysis → Hillshade with Z factor of 2 to accentuate SF's terrain. The hillshade provides visual context showing how SF's hills give way to the flat eastern waterfront where flood risk concentrates.

### Step 3 — Low elevation extraction
Land at or below 3 metres elevation was extracted using the Raster Calculator expression:

```
("dem_sf_clipped@1" <= 3) * "dem_sf_clipped@1"
```

The 3m threshold reflects IPCC medium-scenario sea level rise projections (0.5–1m by 2100) plus storm surge (1–2m), and is consistent with the planning threshold used by SPUR and SF Planning Department.

### Step 4 — FEMA zone filtering and intersection
High-risk FEMA zones were filtered using a provider query:

```sql
"fld_zone" IN ('A', 'AE', 'AO', 'VE')
```

This excludes Zone X (minimal risk), retaining only the high-risk flood designations. The filtered FEMA layer was then intersected with neighbourhood boundaries using Vector → Geoprocessing → Intersection to produce flood-exposed area per neighbourhood.

### Step 5 — Flood exposure scoring
Geometry attributes were added to calculate flood area per polygon. A spatial join summary aggregated total flood area per neighbourhood. Flood exposure percentage was calculated using the Field Calculator expression:

```
CASE
  WHEN "area_sum" IS NULL THEN 0
  ELSE min(("area_sum" / $area) * 100, 100)
END
```

### Step 6 — Visualisation
The final map uses a layered approach: FEMA flood zones categorised by zone type in blue tones (AE: medium blue, AO: light blue, VE: dark blue) at 60% opacity over the hillshade, with low elevation shown in a Blues pseudocolor ramp at 50% opacity, and white neighbourhood outlines with dark-haloed labels.

---

## Repository Structure

```
sf-flood-risk/
├── data/
│   ├── raw/
│   │   ├── fema/
│   │   │   └── FEMA FIRM Flood Hazards (Coastal) - 2021 Update_20260320/
│   │   │       ├── S_FLD_HAZ_AR.shp
│   │   │       └── fema_flood_7131.shp
│   │   └── dem/
│   │       ├── USGS_1M_10_x54y418_CA_SanFrancisco_B23.tif
│   │       ├── USGS_1M_10_x54y419_CA_SanFrancisco_B23.tif
│   │       └── USGS_1M_10_x55y419_CA_SanFrancisco_B23.tif
│   └── processed/
│       ├── neighborhoods_7131.shp
│       ├── fema_flood_7131.shp
│       ├── dem_sf_merged.tif
│       ├── dem_sf_clipped.tif
│       ├── hillshade_sf.tif
│       ├── low_elevation.tif
│       ├── fema_by_neighborhood.shp
│       ├── fema_by_neighborhood_area.shp
│       └── neighborhoods_flood_summary.shp
├── outputs/
│   ├── sf-flood-risk-map.pdf
│   └── sf-flood-risk-map.png
├── sf-flood-risk.qgz
└── README.md
```

---

## How to Reproduce

1. Clone this repository
2. Download FEMA flood zones from [DataSF](https://data.sfgov.org) — search "FEMA FIRM Flood Hazards"
3. Download USGS 1m DEM tiles from [USGS National Map Downloader](https://apps.nationalmap.gov/downloader) — search "San Francisco, CA" → Elevation Products → 1-meter DEM → select CA_SanFrancisco_B23 tiles
4. Copy `neighborhoods_7131.shp` from Project 1 (`sf-walkability/data/processed/`) into `data/processed/`
5. Open `sf-flood-risk.qgz` in QGIS 4.0 or later
6. All processed layers are included in `data/processed/` — no reprocessing needed
7. To re-run the analysis, follow the methodology steps above

**Note:** GDAL/OGR command-line tools are required for the `ogr2ogr` reprojection step. Install via `brew install gdal` on macOS.

---

## Part of SF Urban Planning Portfolio

This is Project 3 of a 4-project QGIS portfolio focused on San Francisco urban planning analysis:

1. Park Walkability Analysis (DataSF parks + buffer analysis)
2. Land Use Change Detection (Sentinel-2 satellite imagery)
3. **Flood & Sea Level Rise Risk Mapping** ← this project
4. Transit Equity Gap Analysis (SFMTA + US Census income data)
