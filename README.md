# Buildings and assessed value in Sheridan County's flood zones

Places Sheridan County, Wyoming's 24,199 mapped structures in or out of the FEMA flood zones, splits each assessor account's building value among its structures by footprint area, and compares the result with two common parcel-based shortcuts.

Project page: https://sandy9687.github.io/projects/sheridan-flood-value/

## Results

- 931 structures in the 1% annual chance floodplain (zones A and AE), 833 in the 0.2% zone.
- Assessed building value in the 1% floodplain: $105.8M (2.0% of the county's $5.20B), or up to $109.4M counting 18 accounts with no mapped structure whose land is centered in the floodplain. 0.2% zone: $134.9M.
- Parcel shortcuts: every parcel touching the floodplain counted whole gives $571.9M (5.4 times); the parcel center in the floodplain gives $142.0M (1.3 times).
- City of Sheridan: 43 structures and $6.9M in the 1% floodplain, 586 structures and $106.9M in the 0.2% zone.
- Clearmont and Tongue River fire districts: about 12% of building value in the 1% floodplain. Agricultural accounts: 6.9%; residential: 1.5%.

## Data (all public, no login)

| Data | Source |
|---|---|
| Parcels with assessor values (named fields only, no owner fields) | Sheridan County public ArcGIS parcel service |
| Flood hazard zones, DFIRM 56033C, effective January 16, 2014 | FEMA National Flood Hazard Layer |
| Structures | USA Structures (FEMA and ORNL) |

## Files

- `flood_value.ipynb`: the analysis in explained sections.
- `outputs/three_counts.csv`, `outputs/exposure_by_place.csv`, `outputs/exposure_by_type.csv`, `outputs/exposed_accounts.csv`.
- `outputs/map_city_flood.*`, `outputs/fig_three_counts.*`: figures.
- `index.html`, `app.js`, `app.css`, `data/data.js`: the web map.

## Run

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace flood_value.ipynb
```

## Limits

Assessed value is not replacement or insured value. Building value is split among an account's structures by footprint area. Structures are placed by their center point. 1,718 accounts (10% of building value) have no mapped structure.
