# portal-scenery

Background scenery for a web page: shapes and pictures only.

- `original/`, `dusk/`: five picture layers, back to front.
- `safety-map/world.bin`: a low-poly world map (coasts, lakes, rivers, heights, land cover, trees), gzip.
- `safety-map/scenery.json`: low-poly landmarks and where they stand.
- `hmo-house/tavern.bin`: a low-poly house with its picture, gzip.

Published versions are never changed. New files get a new version.

## Sources

- Coasts, lakes and rivers: Natural Earth (public domain).
- Land cover: NASA Blue Marble (public domain).
- Heights: Terrain Tiles on AWS. SRTM and GMTED2010 data courtesy of the U.S. Geological Survey; ETOPO1 from NOAA. Simplified and exaggerated.
- Lighthouse, wind turbine and ferry positions: © OpenStreetMap contributors, available under the [Open Database License](https://opendatacommons.org/licenses/odbl/).
- The landmark models were drawn for this map.
- `hmo-house/tavern.bin`: based on [Stylized Tavern Kit / Demo Tavern](https://sketchfab.com/3d-models/stylized-tavern-kit-demo-tavern-2c8be06a53cf4629a12e5b9c53cb8330) by [nico_hartl](https://sketchfab.com/nico_hartl), used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changed: faces turned away from the camera removed, the picture made smaller, the flag recoloured green, and packed into one file.
