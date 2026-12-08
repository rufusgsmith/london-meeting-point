# London Meeting Point Finder

Finding good places in London for people to meet, using OpenStreetMap points of interest, TfL journey data and DESNZ carbon factors.

## Structure

```
data/
  raw/          greater-london-street-map.csv (OSM POIs), conversion-factors-2026.xlsx
  processed/    london_places.csv (cleaned meeting places)
notebooks/
  clean-data.ipynb    raw OSM POIs → london_places.csv
  explore-data.ipynb  charts and maps of the cleaned places
docs/
  DECISIONS.md
```

## Data pipeline

`notebooks/clean-data.ipynb` loads the Greater London OSM POI layer (106,193 rows) and keeps only places people would meet at: cafes, restaurants, pubs, bars, fast food, parks, libraries and community centres. It drops 406 places with no name and 2 duplicates, checks that every lat/lon falls inside London, and saves the result to `data/processed/london_places.csv`.

`notebooks/explore-data.ipynb` counts places by type, measures how far each one is from Charing Cross, maps each type, and looks for outliers with the IQR rule. The 25 outliers are real places on London's edge, so we kept them.

Parks are under-counted because OSM draws most of them as outlines rather than points.

## Setup

```bash
pip install pandas geopandas pyogrio matplotlib
jupyter notebook
```

Run the notebooks from inside `notebooks/`, since they use `../data/...` paths.

## APIs and sources

- TfL Unified API: https://api.tfl.gov.uk/ (key from https://api-portal.tfl.gov.uk/)
- Google Places API (New): https://developers.google.com/maps/documentation/places/web-service/overview (key from https://console.cloud.google.com/)
- DESNZ GHG conversion factors 2026: https://www.gov.uk/government/publications/greenhouse-gas-reporting-conversion-factors-2026 (use the condensed spreadsheet, "Business travel – land" tab)

## Emission factors

kg CO2e per passenger km, from DESNZ 2026 (v1.2), "Business travel – land/sea":

```python
EMISSION_FACTORS = {
    "tube":            0.01549,  # Rail → London Underground
    "dlr":             0.02121,  # Rail → Light rail and tram
    "tram":            0.02121,  # Rail → Light rail and tram
    "overground":      0.03092,  # Rail → National rail
    "elizabeth-line":  0.03092,  # Rail → National rail (no separate factor)
    "national-rail":   0.03092,  # Rail → National rail
    "bus":             0.06360,  # Bus → Local London bus
    "replacement-bus": 0.06360,  # Bus → Local London bus
    "coach":           0.03948,  # Bus → Coach
    "river-bus":       0.01871,  # Ferry → Foot passenger (closest match)
    "walking":         0.0,
    "cycle":           0.0,
}
```
