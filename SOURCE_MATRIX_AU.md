# Australia property due-diligence source matrix (all states + territories)

This matrix is designed for collecting the same property risk/amenity metrics across all Australian jurisdictions.

## National sources (use for every address)

- **Geocoding / basemap**: Google Maps, OpenStreetMap.
- **Powerlines / substations**: AEMO map visualisations.
- **Cell towers**: RFNSA site database.
- **Flood context**: NationalMap + state SES/local council flood overlays.
- **Bushfire context**: State fire authority mapping portals.
- **Schools**: ACARA MySchool + state school finder.
- **Transport (train/bus)**: Google Maps + state transit planners.
- **Aircraft noise / flight path**: Airservices Australia WebTrak and major-airport overlays.
- **Property overlays quick-check**: property.com.au map overlays (where available) for bushfire/flood/heritage screening.

## State & territory planning / hazard portals

- **NSW**: NSW Planning Portal + ePlanning Spatial Viewer + NSW SEED.
- **VIC**: VicPlan + DELWP/DEECA MapShare/Vic emergency layers.
- **QLD**: Queensland Globe + local council City Plan.
- **SA**: PlanSA + NatureMaps.
- **WA**: WA Planning Maps + SLIP/Public Map + local council intramaps.
- **TAS**: PlanBuild Tasmania + LISTmap.
- **ACT**: ACTmapi + EPSDD planning maps.
- **NT**: NT Planning Scheme maps + NR Maps.

## Metric checklist (aligned to your screenshots)

1. Quality of neighbors (sales agent + street view + on-site)
2. Dwelling height / storeys (listing + council records)
3. Dwelling age (property history / title / listing)
4. Land-to-asset ratio (land size vs building area)
5. Price vs suburb median (CoreLogic/DSR/public sold comparables)
6. Land slope (contours on planning map)
7. Main road / thoroughfare exposure
8. Bedrooms / bathrooms / garages fit to target demographic
9. Distance to parks/open space
10. Distance to train station
11. Distance to bus route stop
12. Distance to primary school
13. Distance to high school
14. Distance to private school
15. Distance to supermarket
16. Distance to major retail centre
17. Exposure to powerlines
18. Exposure to T-junction
19. Dwelling orientation
20. Shape of land
21. Dwelling floor plan quality
22. Distance to high-voltage transmission/substation
23. Distance to cell tower
24. Housing commission dwellings concentration
25. Council zoning suitability
26. Flood / king tide zones
27. Bushfire zones
28. Traffic noise zones
29. Flight path corridors
30. Soil quality / reactivity

## Output format recommendation

For each metric, capture:
- **value** (e.g., 1.2 km)
- **pass/fail target** (based on your threshold)
- **source URL** (exact page)
- **evidence note** (how derived)
- **confidence** (high/medium/low)
- **colour status** (🟩 PASS / 🟥 FAIL / 🟨 REVIEW)
- **boxed detail** in brackets (e.g., `[2.0km from nearest school]`)

