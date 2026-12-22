# Drone detection priority planner

A demonstration decision-support tool. It shows where a fixed drone-detection effort would go along the U.S.–Mexico border under different choices of evidence, and how each choice leans toward places that are already well observed.

**Live demo:** served by GitHub Pages from this repository (`index.html`).

## What it does

The opening view asks two questions (which evidence, and how much area), then shows one map and one plain-language result. The other options, all plan measures, the evidence audit and the data notes open below it.

- **Evidence basis:** all associations (17 predictors), robust associations only (elevation, precipitation, distance to military installations), or a population-weighted model (background sampled in proportion to population).
- **Area covered:** the share of the study area a detection effort can cover; the highest-scoring 5 km squares are selected.
- **Exploration reserve:** a share of the effort sent to dark places without reports or nearby airport features that the robust model still rates highly.
- **Held-out capture:** for the robust plan, the rate shown is for the fixed three-predictor set used on the map; the rate with the set reselected inside each training fold is shown beside it.
- **Plan measures:** share of the plan in the brightest quarter of the area and within 5 km of an airport feature (each against the study-area value), median distance to a military installation, overlap with the all-associations plan, known reports inside the plan, and held-out capture rates where they were estimated.
- **Evidence audit:** how each class of association may be used in a decision.
- **Copy priority list:** the selected squares as CSV.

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
