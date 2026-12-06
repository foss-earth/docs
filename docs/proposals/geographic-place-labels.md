# Geographic catalogue: place labels and runways

**Status:** Runway catalogue shipped 2026-12-05. The place-name index and the vector overlay are not implemented.  
**Date:** 2026-12-05.  
**Scope:** A static flight catalogue (search names, airports, runway thresholds) plus the on-screen vector overlay (roads, buildings, place labels, POIs). Each side accepts the top data providers that can legally feed it, through one internal schema.

## 1. Summary

On-screen names, roads, buildings, and POIs are a vector overlay draped on whatever basemap is already selected, including Google Photorealistic 3D Tiles. The overlay reads OpenMapTiles-shaped tiles from a provider list. OpenFreeMap is the default entry, and the other top hosts join through the same decoder. Placement is still a screen-budgeted pass: a geographic index narrows candidates to the view, then collision and importance pick the names that fit.

Share a fetch, a decoder, and a draw path whenever that shared path is the faster one. Split a dataset, a repository, or a renderer when the split wins on bytes, latency, clone size, publish time, or frame cost. The test is which design is fastest. A design that is merely the only tidy arrangement still loses if a shared path is faster.

Flight search and runway spawn use a catalogue downloaded, packed, and published ahead of time. That split is the faster request: a spawn reads one small tile, and it does not download the roads and buildings in a dense vector tile or wait on Overpass. Flight does not ask Overpass for a runway. Nominatim still geocodes place text, and FreeAirportDB still lists nearby airports and fills an elevation the tile left empty. The packer accepts every top source whose terms allow that static derivative, and writes one record shape.

Do not scan every place each frame, and do not precompute a table for every camera latitude, longitude and altitude. The first has cost proportional to the global data size. The second cannot encode arbitrary orientation, tilt, viewport shape, projection, overlap and screen resolution without an impractical number of entries. Precompute stable geographic data, label anchors, runway thresholds, and level-of-detail membership; evaluate camera-dependent visibility at runtime. Flight resolves one airport by a code index and then one tile, not by a live map query.

The useful performance objective is not strict O(1). At least the visible labels must be processed. The objective is **bounded work independent of the total gazetteer size**, except for the logarithmic or cell-query cost of finding relevant spatial partitions. With hierarchical level of detail and a viewport label budget, runtime work should scale with the cells and candidates for the current view, not with all places in the world. A runway lookup scales with one airport's tile, not with the public Overpass queue.

## 2. Current FOSS Earth context

The existing `PoiDescriptor` and POI tracking layer identify interactive meshes whose positions can be tracked by the camera. They do not model geographic names, hierarchy, importance or label placement. Google 3D Tiles are prepared as textured geometry; they do not provide FOSS Earth with a normalized place-name gazetteer. Raster basemaps may already contain baked-in names, but those are provider-specific image content and cannot serve as a consistent, independently prioritized overlay.

Relevant implementation context to re-check during design review:

- `engine/src/layers/types.ts` and `engine/src/layers/poiTracking.ts`: existing interactive POI contract and selection/tracking lifecycle.
- `engine/src/babylon/createTilesRuntime.ts` and `engine/src/babylon/createRasterTilesRuntime.ts`: camera-visible tile selection, frustum logic and screen-space detail concepts that may inform spatial partitioning.
- `engine/src/babylon/anchorPan.ts`, `renderer/src/babylon/paniniGeometry.ts` and `engine/src/babylon/createGlobeRuntime.ts`: projection and viewport behavior. FOSS Earth's Panini projection and partial world viewports mean ordinary camera-to-screen projection assumptions must be verified.
- `engine/src/sprites/`: existing sprite sizing, screen projection and occlusion patterns to assess before creating another renderer.

The vector overlay is one layer service beside tracking POIs. It reuses the sprite, picking, coordinate, and render-on-demand paths. A second label renderer inside the gazetteer would repeat that work, so the catalogue does not draw.

A parallel task is adding that overlay: streamed OpenMapTiles layers for roads, extruded buildings, place and road labels, and POIs, isolated under `engine/src/vector/` and `engine/src/babylon/vector/`, with its own proposal at `docs/proposals/openfreemap-vector-layers.md`. That task owns the draw path. This catalogue owns runway thresholds and the search indexes. The overlay drapes on every basemap and elevation source the globe already offers: Google 3D Tiles, the raster sources in [`rasterBaseMaps.ts`](https://github.com/foss-earth/engine/blob/main/src/map/rasterBaseMaps.ts) (USGS imagery, USGS imagery topo, USGS topo, OpenStreetMap, CARTO Positron, CARTO Dark Matter, OpenTopoMap), and both terrain sources in [`terrainGrid.ts`](https://github.com/foss-earth/engine/blob/main/src/terrain/terrainGrid.ts) (Mapterhorn and AWS Terrarium). Extruded buildings stay off while Google photogrammetry is the basemap, because drawing both meshes costs a frame on top of geometry the photograph already contains. Neither task edits `engine/src/terrain/coastline/`, the ocean files, `app/vite/`, `app/scripts/`, or `app/src/dev/`. The vector provider setting does not retarget the coastline TileJSON, which already uses OpenFreeMap.

Flight's Location lookup is the runway consumer. On 2026-12-05 it stopped calling Overpass and started reading the packed catalogue. The current guide is [runway-catalogue.md](https://github.com/foss-earth/gazetteer/blob/main/docs/runway-catalogue.md). The globe's copy, [engine `searchAirports.ts`](https://github.com/foss-earth/engine/blob/main/src/location/provider/searchAirports.ts), still calls Overpass. Before the switch, runway geometry was loaded on demand from `overpass-api.de` in [0SFS `searchAirports.ts`](https://github.com/0SFS/fly/blob/main/src/flight/location/lookup/searchAirports.ts). The query is one Overpass request for the aerodrome plus runway ways within 5 km. Elevation, when OpenStreetMap has none, and the "airports nearby" list come from FreeAirportDB. Place text goes to Nominatim. The client aborts a lookup at `search.timeout`, whose default is 20 seconds ([engine `searchTuning.ts`](https://github.com/foss-earth/engine/blob/main/src/location/provider/searchTuning.ts)). The behavior is described in [Airport locations](https://github.com/foss-earth/engine/blob/main/docs/airport-locations.md).

That document's last successful runway check is 2026-09-07: KMSP returned in 3.34 seconds with 4 runways. On the evening of 2026-12-05 the same endpoint no longer does that. A GET of the flight's KMSP query returned HTTP 502 in 0.9 seconds with the body "This Overpass API server is currently at capacity." A smaller POST, the aerodrome only, returned HTTP 200 in 33.0 seconds (Overpass API 0.7.62.11, `Access-Control-Allow-Origin: *`). Thirty-three seconds is already past the 20-second client abort, so a late 200 never reaches the parser. The full runway query was not remeasured after that. Public notes describe the same capacity failure from about April 2026 through November 2026. FreeAirportDB still answered KMSP and a nearby search in under a second, with CORS enabled and an elevation, and with no runway geometry. Nominatim still resolved the KMSP aerodrome. The missing piece is the runway tile, and the service that used to provide it is no longer a reliable runtime dependency.

## 3. Goals and constraints

1. Show the most useful geographic context for the current view without filling the screen with names, in one label pass owned by the vector overlay.
2. Work at globe scale and near the surface, including oblique/horizon views, the antimeridian, polar regions, Panini projection and partial world viewports.
3. Avoid per-frame work over the full place database and avoid one DOM element, Babylon mesh or draw call per place.
4. Keep labels stable during small camera motion and transitions; avoid flicker and rapid parent/child replacement.
5. Make place visibility depend on whether a label is useful and fits, not solely on camera altitude or raw distance.
6. Keep data provenance, attribution, update process and license compatible with FOSS Earth.
7. Preserve a low-cost path when labels are disabled or no supported place dataset is loaded.
8. Resolve an airport code to runway thresholds, headings, length and elevation from the published tiles, including when Overpass returns 502 or answers slower than the client timeout.
9. Answer catalogue name and code searches (country, region, city, airport ident) from a static index. Leave street addresses and other unpackaged queries on the existing geocoder.

Not in scope for the first proposal: street-address search, routing, user-created waypoints, changing basemap provider labels, or implementing Google's proprietary label engine. Heliports, seaplane bases, balloonports and closed airports are omitted, matching the flight's current nearby filter.

## 4. Proposed architecture

### 4.1 One offline catalogue

Build one compact, versioned catalogue. Search names, airports, and runways are records in it. Drawn labels are not. Each search record contains at least:

```text
id, name, class, importance rank, parent id,
geographic anchor, optional bounds, label policy, source
```

An airport record adds ident, ICAO, IATA, and elevation. A runway record adds both landing thresholds, true heading, length, end elevations, and displaced-threshold lengths. Search classes are country, region, city or town, and airport. Neighborhoods, landmarks, road names, and points of interest are vector-overlay layers. Drawing them from this catalogue as well would fetch and collide the same names twice.

Use point anchors for cities and airports. Store a parent link when the source has one. Runway geometry hangs off the airport and is not a label.

Sources, as of 2026-12-05:

- **Airports and runways: OurAirports**, public domain ([terms](https://ourairports.com/data/), [Unlicense](https://github.com/davidmegginson/ourairports-data/blob/main/LICENSE)). `runways.csv` is the runway geometry the live path does not have: threshold coordinates, true heading, elevation, length, and displaced threshold ([data dictionary](https://ourairports.com/help/data-dictionary.html)). The published file that day was 4,092,481 bytes, last modified 2026-12-04. `airports.csv` was about 12.8 MB. A checkout already holds the 2026-11-01 airports file at `0sfs/route/build/sources/ourairports-2026-11-01/airports.csv`: 86,330 rows, 12 MB, of which 1,175 are large airports, 4,105 medium, and 42,783 small. Heliports (23,278), closed (13,653), seaplane bases, and balloonports are not packed. The packer drops a runway with no threshold coordinates, a closed flag, a water surface, or a length under 200 m, which is the usable-centerline rule in `parseAirports`. It moves each end in along the centerline by that end's displaced threshold, so departure and arrival use the landing threshold rather than the pavement end. OurAirports length includes displaced pavement; the stored length is the threshold-to-threshold distance.
- **Countries, regions, and populated places: Natural Earth**, public domain, confirmed against [naturalearthdata.com](https://www.naturalearthdata.com/) when the packer is written. These are name-index entries for "Minneapolis", loaded once. The drawn name is the vector overlay's `place` layer.
- **A denser name index, when its terms allow the static site.** GeoNames is CC BY 4.0 and fits if the manifest carries that credit. Who's On First joins per layer, and only for layers whose terms allow GitHub Pages. Each extra source is an adapter into `names.idx`. The client still loads one index.
- **United States runway thresholds: FAA NASR**, already snapshotted under `0sfs/route/build/sources/nasr-2026-10-29/`. Where NASR and OurAirports name the same runway end, the packer keeps the NASR threshold. One record remains. A further national set is the same kind of adapter, admitted when its terms allow the published derivative.

OpenMapTiles already has `aerodrome_label` (name, IATA, ICAO, field elevation) and `aeroway` polygons (`class=runway`, `ref`). Those polygons are the pavement area. They have no displaced-threshold length and no per-end elevation, and they appear only in the high-zoom tile under the camera. Spawn keeps the packed threshold. The overlay may draw the pavement from `aeroway` when that layer is cheap to add to the same decode; it does not become a second spawn source.

The build records every source URL, file date, license, and content hash in `manifest.json`. The browser shows that attribution. Credit to OurAirports is requested by the publisher and is not a license condition. The Location panel's current "OpenStreetMap contributors · FreeAirportDB" line changes with whatever the manifest lists.

### 4.2 Tiles are the index and the distribution

Partition airports and runways into a Web Mercator tile pyramid, `z/x/y`, the same addressing the raster runtime already uses. The vector overlay uses that same addressing for its own tiles, so a view can ask both pyramids with one set of cell ids. A flight resolving KMSP does not scan either pyramid and does not download the vector tile. A small code index maps `KMSP` and `MSP` to one catalogue tile; the client fetches that tile.

Web Mercator is the transport addressing, chosen because static files and the existing tile selector already speak it. It is not a claim that it is the best spherical index. Polar compression, antimeridian splits, and density are part of the validation in section 9. If a measured alternative index is better, the bytes can move to that indexing scheme. They stay static tiles with the payload rules in section 4.7.

Each catalogue tile holds the airports in that cell. Runway thresholds sit in the finest tile that contains the airport, so a coarse fetch does not carry centerlines. The tile is a lookup structure. It is not a precomputed answer for a specific camera pose.

Seed the packer with airport points at z8 and runway thresholds at z10, then let the payload rules move records. Countries, regions, and cities stay in `names.idx` because one loaded index is a smaller search than a pyramid walk.

Two global files sit beside the pyramid, on the star-catalogue pattern of a packed fixed-size record the client can read without downloading the world ([`STAR_RECORD_BYTES`](https://github.com/foss-earth/sky/blob/main/src/starCatalogue.ts)):

- `airports.idx` maps ident, ICAO, and IATA to a tile id and an elevation. Large, medium, and small airports from the November file are on the order of 48,000 records, about a megabyte packed, loaded once.
- `names.idx` maps a normalized name prefix to country, region, city, and airport records. Landmarks are not in this index. "Minneapolis" returns the city from the index; nearby airports are the airport records in that city's tile and its neighbors, which replaces the FreeAirportDB 80 km call for catalogue airports.

Street addresses and other text the indexes do not contain still go to Nominatim. A code that misses `airports.idx` is absent from the catalogue. The client does not fall through to Overpass.

### 4.3 View and candidate filtering

The vector overlay's label layer implements this section. The catalogue tiles are not fed through it.

On a camera or viewport change:

1. Construct a conservative query region from the active camera, viewport, projection and visible globe/terrain. The region must account for the horizon and oblique views; camera latitude/longitude alone is insufficient.
2. Query the spatial hierarchy at an appropriate detail level.
3. Apply inexpensive class/detail and camera-distance bounds to the shortlist. Use squared distance if a true distance check is needed.
4. Project the remaining anchors through the same final projection used to draw the globe. Reject points behind the camera, outside the visible viewport, behind the globe, or below the minimum useful projected size.
5. Apply screen-space collision placement and the viewport label budget.

Camera altitude and distance can cheaply gate candidates, but should not be the main level-of-detail rule. Oblique views can include far places at large apparent scale while excluding nearer places outside the view. Projected screen size/scale, frustum membership and a class-specific useful-scale policy better describe what the person can read.

### 4.4 Relevance, collision and stability

Order candidates using a documented score or lexicographic policy based on:

- Feature class and importance/population or equivalent source rank.
- Current scale/detail level and parent/child relationship.
- Position within the visible viewport (with deliberate edge behavior).
- Existing visibility, to provide hysteresis and reduce label churn.
- Optional future context such as route or selected destination, kept separate from the baseline score.

Place candidates in priority order using a screen-space spatial grid. A label that collides with a higher-priority label is skipped, unless the product explicitly marks it mandatory. Reserve enough space for large-area labels and avoid letting dense landmark labels evict major geographic names. Use category-specific styling and collision padding.

Do not use distance thresholds as a substitute for collision handling. Do not guarantee a label merely because its place is near the camera. A dense city view still needs a screen budget.

### 4.5 Rendering path

Prototype a batched glyph-atlas renderer, preferably reusing FOSS Earth's sprite/render lifecycle rather than making per-label scene objects or DOM nodes. Draw only the selected label set. Confirm how label anchors, billboard sizing, depth testing, terrain/building occlusion and Panini projection interact before locking the draw path.

Two viable paths need measurement:

1. Camera-facing world-space quads rendered with the globe, depth-tested and subjected to the same post-process. This naturally shares world visibility and projection, but text can be distorted by the Panini post-process and needs perspective-aware sizing.
2. A screen-space label pass that projects through the final camera/projection, then draws upright text. This improves text legibility and collision geometry, but must share suitable depth/occlusion information and correctly handle the warped projection.

Avoid DOM-based labels as the default: browser layout, hit testing and per-element transforms add costs and complicate post-process alignment. Avoid CPU readback of the depth buffer per label. The selected implementation must work in the renderer configurations FOSS Earth supports.

### 4.6 Update cadence

Separate camera-following positions from expensive placement decisions. Label anchors should track the camera each rendered frame through the GPU or the already-required projection path. Rebuild the candidate and collision set when the camera, viewport, projection, data residency or selected detail level changes enough to matter. Use hysteresis and short fades for adds/removals. The cadence and movement thresholds must be measured under normal camera motion; do not assume a periodic timer is perceptually stable.

### 4.7 Packed tiles on GitHub Pages

The packer runs offline. It downloads the sources, writes the tiles and the two indexes, and publishes a static tree. Nothing in the browser downloads a CSV or calls a query API for this catalogue.

Publish the tree on GitHub Pages, with `.nojekyll` so the paths are served as files. Version the URL (`/gazetteer/v1/…`) so a schema change is a new prefix. On the evening of 2026-12-05, `https://foss-earth.github.io/` answered `Access-Control-Allow-Origin: *` and `Cache-Control: max-age=600`. The flight app on another origin can read a tile from this host while that header holds; the publish check must confirm the header is still present, because Pages does not offer custom response headers. Ten-minute caching is enough for a versioned tile. Do not assume an immutable CDN lifetime.

Do not put the tree in the app bundle, and do not put it on a path the site deploy deletes. [foss-earth.github.io `deploy.mjs`](https://github.com/foss-earth/foss-earth.github.io/blob/main/scripts/deploy.mjs) keeps only `.gitignore`, `eac-prototype/`, and `examples/` on `gh-pages` and replaces everything else. A gazetteer published into that branch would disappear on the next app deploy. The bytes are a project site of their own, section 4.8, the same separation as [`foss-earth/ocean-data`](ocean-data-and-water-haze.md). The globe and the flight both fetch that origin.

Payload size is a packer constraint, not a runtime guess. A view fetches on the order of the same handful of tiles the imagery path already requests. Each extra request pays a round trip, which on a phone is the expensive part, so a tile that is only a header should not exist. A tile that is a large fraction of a megabyte delays the first names and wastes bytes when the camera only needed the corner. The band to hit:

- **Occupied tile, compressed: 16–64 KiB median, under 128 KiB at the 95th percentile.** Merge a child into its parent when the child would be under 8 KiB. Split a tile, or push its lowest ranks into children, when it would exceed 128 KiB.
- **One view: on the order of 1 MiB or less** at the fine zoom, and well under 200 KiB for a globe or continental view. Report the actual sum; do not treat 1 MiB as a pass if the median tile is already in band and the view simply covers more land.
- **File count: a few thousand occupied tiles, staying well under the 62,581 files** that made the tour's 2026-10-03 content commit take about six minutes to copy into the `gh-pages` cache ([content delivery](https://github.com/UMN-VR/tour/blob/main/docs/content-delivery.md)). Empty tiles are not written. A manifest lists the tiles that exist so the client does not probe missing paths and collect 404s.

Encoding is a packed binary with a per-tile string table, same idea as the 16-byte star record: smaller than GeoJSON, and smaller than a general vector-tile codec for this narrow schema. Keep a JSON fixture of the same records for tests. MapLibre's vector tiles are a precedent for the pyramid and the symbol budget, not the required wire format.

The manifest is the contract the client trusts: schema version, source dates and licenses, tile count, compressed-size histogram, and the index byte sizes. A publish that misses the size band or the file-count budget fails the build. The first packing run is what turns the band into a measured histogram; the numbers above are the acceptance window for that run, taken from request overhead, a viewport's tile count, and the tour's file-count experience. They are not a claim that 16 KiB is optimal.

### 4.8 Repositories

Two new repositories under the foss-earth organization. Geography is Earth-owned ([agent task index](../agent-start.md)); 0SFS and the tour consume it and do not get a copy of the tiles or a second packer. Checkouts sit beside the others at `~/gh/foss-earth/gazetteer` and `~/gh/foss-earth/gazetteer-data`.

| Repository | Owns | Does not own |
| --- | --- | --- |
| `foss-earth/gazetteer` | The format, the reader, the packer, the fixture tests, and the publish command. Package `@foss-earth/gazetteer`. | Rendered labels, runway spawn, and the world tile tree. |
| `foss-earth/gazetteer-data` | The published files and their GitHub Pages site, `https://foss-earth.github.io/gazetteer-data/`. | The packer, the apps, and the source CSV or shapefile downloads. |

`gazetteer` depends on neither `engine` nor `fly`. `engine` and `fly` depend on `@foss-earth/gazetteer` for the reader. That is the opposite of today's runway parser, which is copied into both [engine](https://github.com/foss-earth/engine/blob/main/src/location/provider/searchAirports.ts) and [fly](https://github.com/0SFS/fly/blob/main/src/flight/location/lookup/searchAirports.ts). Label placement stays in `engine`. Departure and arrival stay in `fly`, using the runway records the reader returns. `foss-earth/docs` keeps this design record until a current guide in `gazetteer` describes the shipped behavior.

Inside `gazetteer`:

```text
src/format.ts     reader and record layout
src/pack.ts       source rows to tiles and indexes
src/publish.ts    writes the tree, enforces section 4.7, pushes gazetteer-data
test/fixtures/    a tiny deterministic world, not the real catalogue
build/            gitignored downloads and local output
```

Source files are downloaded into `build/sources/` for a packing run and are not committed. The manifest in the published tree is the record of which file, date, and hash was packed. The airports CSV already under `0sfs/route/build/sources/` is a route snapshot, not this catalogue's source.

Inside `gazetteer-data`, `main` is a short README that points at the Pages site and the format repo. Tiles are not on `main`, so a clone of either repo is not a clone of the world. GitHub Pages serves the `gh-pages` branch:

```text
v1/manifest.json
v1/airports.idx
v1/names.idx
v1/tiles/{z}/{x}/{y}.bin
```

One schema version is one directory. A rebuild replaces that directory as a whole, so a new OurAirports day does not leave the previous tiles beside the new ones. The tour's content publish keeps old files on purpose and is not a garbage collector; this publish is. A schema change adds `v2/` and leaves `v1/` until `engine` and `fly` both request `v2`. The publish command lives in `gazetteer` and pushes only `gazetteer-data`. It does not run the Earth site deploy.

A third repository, or a repository per provider, has to beat this pair on clone size, publish time, or request count. A provider is an adapter in the packer or a row in the vector provider table. Neighborhood and landmark names are drawn by the overlay, so they are not another packed class and not another repo.

### 4.9 One decoder, the top providers

The client uses one selected vector provider at a time, the same way the basemap control uses one imagery source. Downloading every provider for one view would multiply bandwidth. Switching providers swaps the URL template and the attribution. The decoded records stay the same, so roads, buildings, labels, and points of interest do not each grow a client.

OpenMapTiles is the shared schema, so one decoder covers every host that publishes it. A host with different layer names gets its own adapter when that adapter is the faster way to support the host: less code and less runtime work than a second client. A host stays on the shared decoder when the shared decoder is faster. The first table is the set that wins that test today.

| Provider | What it supplies | How it joins |
| --- | --- | --- |
| OpenFreeMap `https://tiles.openfreemap.org/planet` | OpenMapTiles planet, no key, CORS open. The coastline path already requests this TileJSON. | Default vector provider. |
| MapTiler | The same OpenMapTiles schema, with an API key. | Same decoder. Hidden until a key is set, as CARTO is. |
| Any other OpenMapTiles TileJSON | VersaTiles or a self-hosted tileserver, when the layer names match. | A URL row. Same decoder. |
| Protomaps | A planet vector basemap with its own layer names. | An adapter into the same road, building, place, and POI records when that adapter is faster than a second pipeline. |
| OurAirports | Global airports and runway thresholds, public domain. | Catalogue packer. |
| FAA NASR | US runway thresholds. | Catalogue packer. Overrides OurAirports for the same end. |
| Natural Earth, and GeoNames when credited | Country, region, and city search names. | `names.idx` adapters. |

Mapbox Streets and Esri vector tiles use other schemas and other terms. Each joins when one adapter is faster than a separate client, and the terms allow it. The raster basemaps and Google 3D Tiles stay the imagery providers they already are. The vector provider is independent of that choice, so one label renderer sits on any of them.

## 5. Complexity and performance target

Let N be all catalogue records, V the geographic cells queried for the current view, K the bounded shortlist returned from those cells, and L the selected labels that fit on screen.

- A full scan is O(N) per update and is rejected.
- A hierarchical lookup should be approximately O(log N + V + K), depending on the chosen index and region-query implementation.
- Candidate ordering is O(K log K) if sorting is needed. Screen-grid collision checks should be local/output-sensitive, not compare every candidate with every other candidate.
- Rendering should batch the L visible labels; rendering cost is at least O(L), and L is constrained by viewport size and label density policy.
- The global view is the important worst case: hierarchical precomputed summaries must prevent K from growing to N merely because the camera sees a large portion of Earth.
- A runway resolve is one index lookup plus one tile fetch. It stays off the vector-tile download. Combining them would be one less system and a larger, slower spawn request, so the split stays.
- A further split, of renderer, repository, or provider client, lands only with a measurement that shows it faster than the shared path.

The implementation should publish measured costs for candidate query, projection/visibility filtering, placement, draw calls, GPU time, memory and data transfer. Establish targets on representative desktop and mobile devices before selecting hard caps. A claim of “O(1)” should only be used relative to N and only after explaining the fixed cell/label budget assumptions.

## 6. Alternatives and reasons to compare them

| Approach | Strength | Main limitation | Decision |
|---|---|---|---|
| Scan every place and check camera distance | Simplest baseline | O(N); distance misses view orientation and overlap | Reject for production; retain as a benchmark oracle on tiny fixtures |
| Precomputed lat/lon/altitude pose table | Fast lookup for exact indexed pose | View direction, tilt, FOV, viewport, projection and resolution explode the table space; poor interpolation | Reject as the main architecture |
| Fixed-radius ranges only | Cheap additional candidate gate | Does not identify in-view or non-overlapping labels; behaves poorly on oblique views | Use only as a coarse filter |
| Geographic quadtree/S2/tile hierarchy + screen collision | Bounded local candidate set; supports global LOD and arbitrary view direction | Requires data preprocessing, conservative view-region query and a custom 3D placement/render integration | Leading placement architecture. Transport addressing is the Web Mercator pyramid in section 4.2; a different cell id stays inside the file if measurement asks for it |
| Live Overpass, Nominatim, and FreeAirportDB | No dataset to publish | Overpass is at capacity or slower than the 20-second client timeout; FreeAirportDB has no runway geometry | Reject as the source of labels and runways. Flight runways moved to the catalogue on 2026-12-05. Nominatim stays for text the catalogue does not contain, and FreeAirportDB stays for nearby airports |
| Static tiles on GitHub Pages for search and runways | One small fetch for a spawn; no query server | Build, license, and file-count discipline; Pages cache and CORS are not ours to set | Selected for the catalogue. Drawn labels use the vector provider instead, because a second label tile would repeat the same names. See sections 4.7 through 4.9 |
| One client per vector host, or one packed copy of every provider | A provider can ship before the schema is shared | Duplicate decode, cache, and draw cost; a view that fetches every host spends the bandwidth of all of them | Reject. One decoder, one selected provider, adapters where the schema differs |
| GPU transform/cull every catalogue record | Potentially avoids CPU projection of each record | Still processes/uploads global data unless partitioned; GPU label collision/priority and text layout are difficult; readback is costly | Red-team as a possible later optimization, not assumed superior |
| Offline precomputed label placements | Very low runtime placement cost for known 2D views | Cannot cover arbitrary 3D camera poses, Panini, device viewports and dynamic overlays without many variants | Compare as a cache or broad-view seed, not the sole solution |
| Adopt MapLibre-style vector-tile symbol pipeline | Mature symbol priority/collision concepts and tile-based data patterns | MapLibre's 2D projection and full renderer may not integrate cleanly with FOSS Earth's globe, Panini, depth and renderer lifecycle | Borrow the algorithms; investigate reuse/integration before reimplementing |
| Use labels baked into existing raster basemaps | Nearly no separate overlay placement cost | Provider-specific, not selectable by FOSS Earth, inconsistent across raster/Google 3D modes | Keep as fallback/content, not the canonical place-label feature |

## 7. Research basis

The following establish useful public design precedents; none proves FOSS Earth's optimal implementation:

- Google Maps publicly exposes marker collision behavior and priority, including marker-vs-label collision on vector maps. Its public API does not document the internal basemap label-placement engine: [Google Maps marker collision management](https://developers.google.com/maps/documentation/javascript/examples/marker-collision-management).
- MapLibre provides symbol ordering and overlap controls, plus an explicit collision index with a screen-space grid: [symbol layer specification](https://maplibre.org/maplibre-style-spec/layers/), [collision index source](https://github.com/maplibre/maplibre-gl-js/blob/main/src/symbol/collision_index.ts).
- S2 demonstrates a hierarchical decomposition of a sphere with cells representing points and regions: [S2 cell hierarchy](https://s2geometry.io/devguide/s2cell_hierarchy.html).
- Cesium labels support distance display conditions and depth-test controls, useful precedents for globe label visibility and occlusion: [Cesium Label API](https://cesium.com/learn/cesiumjs/ref-doc/Label.html).

The complete upstream implementations, current versions, licenses and any materially newer alternatives should be rechecked during red-team review.

## 8. Open decisions before implementation

1. Countries, regions, populated places, airports, and runways are decided in sections 4.1 and 4.9, subject to re-reading Natural Earth's terms when the packer is written. Neighborhoods, landmarks, roads, and points of interest are vector-overlay layers. A further provider joins when one adapter is the faster way to add it.
2. Web Mercator `z/x/y` is the file layout, and section 4.8 is the repository split. The first packing run is recorded in the [runway catalogue guide](https://github.com/foss-earth/gazetteer/blob/main/docs/runway-catalogue.md): 46 tiles, median about 27 KiB, 95th percentile under 128 KiB. Whether a measured spherical index should replace that addressing, with the same payload rules and the same two repositories, is still open.
3. Can either rendering path preserve legibility, depth behavior and exact camera alignment under Panini and supported renderer backends?
4. Which entity types deserve always-visible treatment, and which are optional? How should selected destinations or routes influence priority later?
5. What are acceptable per-update CPU/GPU budgets, maximum visible-label density, and transition behavior on mobile? Download size is the band in section 4.7, revised only if the packing histogram shows the band cannot be met without dropping a required class.
6. Are labels controlled by one setting, by categories, or simply always enabled where data is available? Do not add controls until user value is established.

## 9. Proposed validation plan

Before committing to an architecture, implement a non-product benchmark/prototype that can compare at least the leading index and rendering options against a full-scan correctness oracle on small datasets. Record the index query, candidate count, placement, draw and memory costs separately.

Validate representative views: full globe; continental; dense urban overhead; dense urban oblique; low-altitude forward flight; horizon; antimeridian; high latitudes; Panini and rectilinear; narrow and partial viewports; resize; and abrupt camera movement. Include camera motion that changes heading while preserving the same geographic center.

Acceptance evidence should include:

- Every label shown by the optimized path is eligible under the oracle's view, scale and priority rules on deterministic fixtures.
- Candidate counts do not scale with all N when view/LOD is unchanged; global-scale data uses coarse summaries.
- No material label overlaps in the selected set, except explicitly allowed pairs.
- No backside labels; clear behavior for terrain/building occlusion is documented.
- Stable labels do not churn during small camera motion; transitions remain readable during zoom and orbit.
- No per-place DOM/mesh allocation; draw calls and GPU allocations stay bounded by the chosen batches.
- Cost, memory and transfer budgets are reported on desktop and mobile-class devices, with cold and warm data.
- Existing map rendering, camera projection and input behavior remain intact when labels are disabled and when data is unavailable.
- The packing run publishes the compressed-size histogram, file count, and index sizes, and fails if it misses the section 4.7 band.
- KMSP, EGLL, and a small airport with a displaced threshold resolve to the same departure and arrival thresholds the current `airportSpawn` rules expect, from the tile alone, with Overpass and FreeAirportDB blocked. On 2026-12-05 a KMSP runway departure in the flight app teleported from the published tiles. EGLL and a displaced-threshold spawn were not rechecked in the app.
- A catalogue name ("Minneapolis") and a code ("KMSP" / "MSP") resolve from the indexes. Codes do: `KMSP` and `MSP` read tile `6/15/23`. The place-name index is not built, so a city name still uses the geocoder. A street address still uses the geocoder. A code that is not in the index does not call Overpass.

## 10. SOTA red-team prompt

Copy the prompt below into the selected research/coding agent with access to the FOSS Earth checkout and web research. Provide the proposal and current source tree as context. Ask it to analyze and report only; do not authorize implementation.

```text
You are an independent senior geospatial rendering and performance reviewer. Your job is to red-team the attached FOSS Earth Geographic Place Labels proposal and identify the best technically defensible design under its stated product goals. Do not assume the proposal's preferred hybrid architecture is correct. Try to falsify it.

Context and target:
- Product: FOSS Earth, a globe renderer with raster terrain/imagery, optional Google Photorealistic 3D Tiles, oblique flight-like camera views, rectilinear and Panini projection paths, multiple renderer backends and mobile targets.
- Feature: geographic labels for countries, regions, cities/towns, neighborhoods and landmarks, chosen by visible scale, importance, camera view and available screen space. The same static catalogue resolves airport codes to runway thresholds for 0SFS flight.
- Distribution constraint, already chosen: download runway and search sources offline, pack them in `foss-earth/gazetteer`, and host those tiles on the `gh-pages` branch of `foss-earth/gazetteer-data`. Drawn labels, roads, buildings, and points of interest are one vector overlay with a provider table (OpenFreeMap by default, OpenMapTiles hosts through the same decoder). Do not recommend a runtime Overpass or FreeAirportDB dependency for runways. You may reject the tile addressing, the payload band, the two-repository split, or a source on evidence. A split has to be the faster design, not the only tidy one. Do not propose a repository or a renderer per class, zoom, or provider.
- Priorities, in order: lowest measured performance impact, strong label stability/legibility, good screen-space use, geographically relevant information, a runway resolve that does not depend on a live query service, maintainable and licensable data pipeline.
- User asks for “O(1) at runtime.” Interpret this carefully: establish what can be independent of total gazetteer size N, account for output-sensitive work in the number of displayed labels L and candidate cells V, and reject misleading complexity claims.
- Read the proposal and inspect the actual checked-out source before recommending an architecture. Relevant starting points include engine/src/layers/types.ts, engine/src/layers/poiTracking.ts, engine/src/babylon/createTilesRuntime.ts, engine/src/babylon/createRasterTilesRuntime.ts, engine/src/babylon/anchorPan.ts, engine/src/babylon/createGlobeRuntime.ts, renderer/src/babylon/paniniGeometry.ts, engine/src/sprites/, engine/src/location/provider/searchAirports.ts, and 0SFS fly/src/flight/location/lookup/searchAirports.ts. Also read foss-earth.github.io/scripts/deploy.mjs for what a Pages deploy deletes. Follow repository AGENTS.md and read relevant map/camera/rendering guidance. Verify the current branch/state where possible.
- Research primary sources: current MapLibre symbol placement/collision implementation and vector tile model; Cesium label collection/decluttering/distance/depth behavior; Google Maps public collision APIs and any public documentation of its actual label engine; spherical spatial indexes such as S2, HTM, HEALPix, 3D R-trees/BVHs, cube-sphere quadtrees and vector-tile indexes; GPU-driven culling/placement literature and current browser graphics capabilities; viable place-name datasets and their terms. Prefer papers, official specifications/docs and source code. Give dates/versions and links. Clearly distinguish observed source facts, benchmark facts and your inference. Do not claim Google's proprietary internals are known unless a primary source proves it.

Questions you must answer:
1. What are at least five materially different architectures, including (a) brute force baseline, (b) 2D vector-tile/symbol engine integration, (c) separate globe-aware spatial index plus screen-space placement, (d) GPU-driven candidate/cull/placement, and (e) precomputed scale/cell summaries or placements? Include hybrids where useful.
2. For each, specify preprocessing/data format, camera-view query, oblique/horizon/Panini handling, label LOD selection, collision and priority behavior, rendering integration, complexity, memory/network costs, implementation risk, licensing risk and mobile suitability.
3. Identify what FOSS Earth already implements that can be reused without coupling place labels to unrelated terrain/Google tile internals. Identify projection, partial viewport, depth-buffer, lifecycle and draw-order traps from source inspection.
4. Is reusing the existing terrain/imagery tile hierarchy actually better than a separate S2/cube-sphere/3D index? Compare measured or derivable costs, seams, polar handling, density, data residency and ownership. Do not default to S2 merely because Google created it.
5. Is CPU screen-space collision placement the best tradeoff, or can a GPU or hybrid approach improve total cost without CPU readback, unstable placement or poorer text? Give a concrete dataflow for the strongest alternative.
6. Is a glyph-atlas renderer the best fit? Compare world-space billboards, final-screen-space labels, an existing sprite path, a MapLibre/vector-renderer reuse path and DOM overlays. Include how each behaves under Panini, depth occlusion, CSS-pixel sizing and WebGPU/WebGL.
7. What should “relevant” mean? Propose a deterministic rank policy and hierarchy transitions that protect country/city context while avoiding label overload, abrupt swaps and low-value clutter. Explain how labels under the toolbar or outside a partial viewport are excluded.
8. The proposal selects OurAirports for airports and runways, Natural Earth for coarse names, static Web Mercator tiles on a sibling GitHub Pages site, and a 16–64 KiB compressed tile band. Check each claim against the current license text, the Pages response headers, and the deploy script. Say what fails if neighborhoods must come from OpenStreetMap's ODbL. Do not choose a data source without tracing its actual license/terms and redistribution requirements.
9. What is the smallest decisive benchmark/prototype that could distinguish the top two architectures? Define datasets, devices, camera trajectories, warm/cold cases, measurements, correctness oracle and pass/fail thresholds. Avoid invented numeric budgets: derive baseline costs first and propose explicit thresholds with rationale.
10. What evidence would falsify the leading recommendation? Name at least three concrete failure conditions and what architecture would replace it.

Method requirements:
- Separate offline preprocessing, per-camera-update selection and per-frame drawing costs.
- Analyze full-globe, continental, dense-city, low-altitude forward-looking, high-obliquity, horizon, antimeridian, polar, Panini, narrow/partial viewport, rapid orbit and zoom transition cases.
- Use output-sensitive complexity. Define N, V, K and L; include worst cases where a global view exposes most records, dense cells return huge candidate lists, or camera movement causes churn.
- Compare CPU time, GPU time, draw calls, allocations/GC, memory, bytes downloaded, startup impact and label quality/stability. Do not optimize only the algorithmic Big-O while ignoring JS allocations, text shaping, GPU transfers or data fetches.
- Treat static data/index creation as an explicit offline step where viable; record provenance and source versions. Keep Google tile data and credentials out of a new place-name pipeline unless authorized and terms permit it.
- Include a no-label/labels-disabled baseline and estimate incremental cost.
- Be adversarial: include a plausible architecture that is better than the proposal, not just a list of risks. Attempt to disprove your own final choice.

Deliverable format:
A. Executive decision: one recommended setup and why, plus confidence and unresolved assumptions.
B. Architecture comparison table with the dimensions above.
C. A precise runtime dataflow diagram and complexity statement, including unavoidable O(L) work and worst-case K.
D. Findings from FOSS Earth source inspection with file paths and line references.
E. Primary-source research links with source date/version and claim each supports.
F. Benchmark/prototype plan with metrics and explicit proposed thresholds.
G. Red-team findings: strongest counterproposal, failure modes, and what evidence would change your mind.
H. Corrected proposal text or a prioritized list of changes to the attached proposal.

Do not say you have “proved no better way exists” unless you define a bounded hypothesis space, assumptions and an exhaustive or formally justified comparison. In ordinary design review, state that global optimality is unprovable, then provide the strongest evidence-backed Pareto recommendation and the smallest experiment that could overturn it. Do not implement code, modify files, install dependencies, contact external people, or publish anything.
```
