# Drone detection priority planner

A demonstration decision-support tool. It shows where a fixed drone-detection effort would go along the U.S.–Mexico border under different choices of evidence, and how each choice leans toward places that are already well observed.

**Live demo:** served by GitHub Pages from this repository (`index.html`).

## What it does

The page asks two questions, then shows one map and one plain-language result. Everything else is in one section, "More detail for analysts".

- **Which evidence to use:** all patterns (every association with past reports, 17 predictors) or robust patterns only (the associations that held up in every test: elevation, precipitation, distance to military installations).
- **How much area can be covered:** 5%, 10% or 20% of the study area. The highest-scoring 5 km squares are picked until that limit is reached; together they are the picked area.
- **Result:** the share of the picked area in brightly lit places (the brightest quarter of the study area at night), where people are likely to notice drones, compared between the two evidence choices.
- **Click a place:** whether it was picked, its rank, the main reasons, and past reports there.
- **For analysts:** an exploration reserve (20% of the effort sent to dark places without reports or nearby airport features that the robust patterns still rate highly), the population-weighted model, military installations, the evidence class of each pattern, held-out capture rates for 10% and 20% coverage, and the picked squares as CSV.

## Read before using

Scores come from presence–background logistic regression models of FAA drone-sighting reports. They rank places by how likely a *report* is, which combines drone activity with how easily drones are seen and reported. Robust associations survived model, design and geocoding checks; that does not show that acting on them improves outcomes. This is a demonstration, not an operational system, and it has not been evaluated with users.

## Data

| File | Contents |
|---|---|
| `cells.json` | 5 km squares (EPSG:6350 grid index), area represented (km², column `n`), area-weighted model scores (log-odds), share bright, share within 5 km of an airport feature, median distance to a military installation (km), median elevation (m), report count (reports in squares with no sampled cell are counted in the nearest square), centre longitude/latitude |
| `reports.json` | Locations of 385 cleaned FAA UAS sighting reports (2019–2025), in grid units |
| `military.json` | Military installation footprints derived from OpenStreetMap military features |
| `outlines.json` | State lines (U.S. Census Bureau cartographic boundary files, 2023, 1:20 million) and the study-area outline |

Sources: FAA UAS Sightings Reports; USGS 3D Elevation Program; GPCP precipitation; MODIS NDVI; VIIRS nighttime lights; LandScan USA (used in model fitting only); © OpenStreetMap contributors (ODbL); U.S. Census Bureau.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. The page fetches its JSON files, so it does not work when opened directly from disk.
