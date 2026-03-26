# Property results: 11 Hazel Street, Horsham VIC 3400

## Where to see results

This file is now the **results sheet** for this property.

## Data sources used

- OpenStreetMap Nominatim (address geocoding): https://nominatim.openstreetmap.org
- OpenStreetMap Overpass API (nearby amenities/infrastructure): https://overpass-api.de
- Framework/targets reference: `SOURCE_MATRIX_AU.md`

## Subject property coordinate

- Geocoded point: **-36.7067287, 142.1920675** (Nominatim).

## Results (available now)

| # | Metric | Target | Value | Pass/Fail | Source | Confidence | Notes |
|---|---|---|---:|---|---|---|---|
| 9 | Proximity to parks / open space | < 500m | 151.8m | ✅ Pass | Overpass | Medium | Nearest mapped `leisure=park`. |
| 10 | Proximity to train station | < 2km | 789.6m | ✅ Pass | Overpass | Medium | Nearest mapped `railway=station`. |
| 11 | Proximity to local bus route stop | < 1km | 788.9m | ✅ Pass | Overpass | Medium | Nearest mapped `highway=bus_stop`. |
| 12 | Proximity to primary school | < 3km | 321.4m | ✅ Pass | Overpass | Low-Med | School type inferred from OSM naming/tag heuristics. |
| 13 | Proximity to high school | < 5km | 792.7m | ✅ Pass | Overpass | Low-Med | High school classification inferred from OSM naming/tag heuristics. |
| 14 | Proximity to private school | < 10km | 1303.4m | ✅ Pass | Overpass | Low | Private classification inferred from OSM naming/operator/religion tags. |
| 15 | Proximity to supermarket | < 3km | 948.6m | ✅ Pass | Overpass | Medium | Nearest mapped `shop=supermarket`. |
| 16 | Proximity to major retail centre | < 10km | 1027.4m | ✅ Pass | Overpass | Low-Med | Nearest mapped `shop=mall`; verify via Google Maps. |
| 22 | Proximity to High Power Transmission Line & Substation | > 100m | 3978.4m (power line) | ✅ Pass | Overpass | Low-Med | Distance to nearest mapped `power=line` way centroid; needs AEMO/VIC validation. |
| 23 | Proximity to Cell Tower | > 400m | 3282.7m | ✅ Pass | Overpass | Low | Nearest `man_made=tower/mast` with telecom-like tags; verify with RFNSA. |


## Property.com.au overlay path (requested)

You can use property.com.au as a **first-pass overlay shortcut** for:
- Bushfire overlay
- Flood overlay
- Heritage overlay

Example you shared:
- https://www.property.com.au/vic/horsham-3400/margaret-st/4-pid-3631500/

For this run environment, direct extraction from property.com.au was blocked by anti-bot protection (KPSDK challenge), so I could not programmatically read overlay values here.

Recommended fallback for authoritative checks on this Horsham property:
- Bushfire: VicPlan / CFA planning overlays
- Flood: VicPlan + local council flood overlays
- Heritage: VicPlan planning overlays (heritage controls)

## Remaining metrics (not yet automated in this run)

These can be checked from the official VIC/AU sources, but were not auto-collected in this run because many need map-layer interpretation, listing-photo review, or paid/private datasets.


1. Quality of neighbors  
2. Dwelling height  
3. Dwelling age  
4. Land to asset ratio  
5. Price relative to median value  
6. Land slope  
7. Main road / thoroughfare  
8. Bedrooms / bathrooms / garages fit  
17. Exposure to powerlines (visual exposure, not just mapped distance)  
18. Exposure to T-junction  
19. Dwelling orientation  
20. Shape of land  
21. Dwelling floor plan  
24. Housing commission dwellings  
25. Council zoning  
26. Flood / king tide zones  
27. Bushfire zones  
28. Traffic noise zones  
29. Flight path corridors  
30. Soil quality

## Why these were not auto-filled yet

- Some sources are paid or login-gated (e.g., full sold-price datasets).
- Some checks are visual/judgement based (e.g., floor plan quality, neighbor quality, T-junction exposure from street view).
- Council/planning hazard layers often require manual map inspection rather than a public bulk API endpoint.

## Method notes

- Distances are straight-line (haversine) from the property geocode to nearest mapped feature center.
- OSM coverage and tagging vary by location; treat as screening-level only.
- Next step: manually verify pending items against official VIC/state portals listed in `SOURCE_MATRIX_AU.md` and append values here.
