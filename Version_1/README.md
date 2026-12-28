# Version 1: 37 regions

America's cultural regions, drawn county by county: 3,220 counties placed into 37 regions in six families.

## Contents
- `maps/`: the interactive D3 maps. `index.html` is the map with a legend, `bold.html` adds major city labels, and `linkedin.html` is the 4:5 social layout.
- `exports/`: static images of the map (TIFF at 300 DPI, JPEG, and a LinkedIn JPEG).
- `data/`: `counties.csv` (FIPS, county, state FIPS, region id, region, family), `regions.json` (region ids, names, families) and `metadata.json`.

## Regions (county count)
- **Northeast:** New England (66), Upstate NY (41), NYC Metro (24), Mid-Atlantic (41), Upper Appalachia (115), Chesapeake (40)
- **Midwest:** Upper Midwest (171), Lower Midwest (227), Great Lakes (106), Ohio River Valley (149), Northwoods (79)
- **The South:** Mid-Atlantic South (160), Lower Appalachia (183), Upland South (137), Deep South (396), The Ozarks (71), Cajun / Acadiana (23), Gulf Coast (42), Central Florida (27), Texas Heartland (110), Rio Grande (25), Lowcountry (23)
- **Caribbean U.S.:** South Florida (9), Puerto Rico (78)
- **Frontier:** Northern Great Plains (208), Southern Great Plains (277), Rocky Mountains (113), Southwest (60), Great Basin (41), Columbia Plateau (55)
- **Pacific:** Cascadia (42), NorCal (8), SoCal (8), Bay Area (12), Central Valley (19), Hawaii (5), Alaska (29)

## Method and sources
Regions were adapted from several popular cultural-region maps. I compared where they agree and where they don't, then worked through the disputed edges one county at a time. Edges are approximate.

- Geometry: US Census county boundaries via us-atlas.
- Projection: Albers equal-area with Alaska, Hawaii and Puerto Rico insets.
- Built with D3 and TopoJSON.

The maps load their geometry from a CDN, so open them with an internet connection.
