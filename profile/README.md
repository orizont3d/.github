# Orizont: open tools for 3D web maps

Small, focused TypeScript packages for maps that tell a story in 3D: the sky, the Sun and its shadows, terrain, trees, models, paths and the data behind them.

## Map stories and the engine

| Repository | What it is |
| --- | --- |
| [orizont](https://github.com/orizont3d/orizont) | The open engine behind MapTheClouds Map Stories: a map viewer for cities on open data, with MapLibre GL JS and Three.js. [Live app](https://stories.maptheclouds.com) |
| [@orizont3d/maplibre-story](https://www.npmjs.com/package/@orizont3d/maplibre-story) | Map stories on any MapLibre GL JS map: chapters with camera, text and layer state, keyboard and screen reader ready, plus the story page layout. [Live demo](https://orizont3d.github.io/maplibre-story/) |
| [@orizont3d/maplibre-story-scene](https://www.npmjs.com/package/@orizont3d/maplibre-story-scene) | The optional scene engine for those stories: relief, light and sky by the hour, 3D trees, charts and transitions. |
| [maplibre-story-examples](https://github.com/orizont3d/maplibre-story-examples) | Thirty map stories of Cluj-Napoca, each played by one page. [Live](https://examples.maptheclouds.com/) |

## Tools

| Package | What it does | Demo |
| --- | --- | --- |
| [@orizont3d/maplibre-three-models](https://www.npmjs.com/package/@orizont3d/maplibre-three-models) | Places glTF / GLB models and Three.js objects at lng/lat, at true scale, standing on the terrain. | [Live demo](https://orizont3d.github.io/maplibre-three-models/) |
| [@orizont3d/maplibre-paths](https://www.npmjs.com/package/@orizont3d/maplibre-paths) | Trails that draw themselves, great-circle arcs, objects moving along routes and a follow camera. | [Live demo](https://orizont3d.github.io/maplibre-paths/) |
| [@orizont3d/maplibre-trees](https://www.npmjs.com/package/@orizont3d/maplibre-trees) | Thousands of seeded procedural 3D trees from GeoJSON points, with level of detail, seasons and wind. | [Live demo](https://orizont3d.github.io/maplibre-trees/) |
| [@orizont3d/maplibre-sun-shadows](https://www.npmjs.com/package/@orizont3d/maplibre-sun-shadows) | Shadows of buildings and trees at any date and time, as GeoJSON you can draw and measure. | [Live demo](https://orizont3d.github.io/maplibre-sun-shadows/) |
| [@orizont3d/maplibre-sky](https://www.npmjs.com/package/@orizont3d/maplibre-sky) | The sky and fog colors from the real Sun, plus optional rain, snow, clouds and valley fog. | [Live demo](https://orizont3d.github.io/maplibre-sky/) |
| [@orizont3d/maplibre-terrain-look](https://www.npmjs.com/package/@orizont3d/maplibre-terrain-look) | Hypsometric tints, bathymetry, chromatic hillshade and labeled contours, as plain style JSON. | [Live demo](https://orizont3d.github.io/maplibre-terrain-look/) |
| [@orizont3d/astronomy](https://www.npmjs.com/package/@orizont3d/astronomy) | The Sun, day length, twilight, seasons, the Moon, eclipses and planets, in plain TypeScript. | |
| [@orizont3d/relief](https://www.npmjs.com/package/@orizont3d/relief) | Terrain analysis on an elevation grid: slope, aspect, curvature, sky view factor, geomorphons and hillshade. | |
| [@orizont3d/choropleth](https://www.npmjs.com/package/@orizont3d/choropleth) | Classification, accessible color ramps and a legend model for choropleth maps, independent of any map library. | |
| [@orizont3d/ingest](https://www.npmjs.com/package/@orizont3d/ingest) | Turns a user's file (GeoJSON, CSV, GPX, KML, Shapefile, WKT) into clean WGS 84 GeoJSON, with no network. | |

The tools and maplibre-story are MIT licensed; the engine and maplibre-story-scene are Apache-2.0. Each repository states the licenses of its data and texts.

Works with MapLibre GL JS. Not affiliated with or endorsed by the MapLibre project.

by [MapTheClouds](https://maptheclouds.com)
