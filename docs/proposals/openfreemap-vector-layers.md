# OpenFreeMap vector layers

**Status:** Implemented in the engine. Roads, buildings, labels, and points of interest default off.
**Date:** 2026-12-05.
**Source:** OpenFreeMap `https://tiles.openfreemap.org/planet` (TileJSON 3.0.0, measured 2026-12-05). No API key. CORS allows any origin.

## What was measured

The TileJSON `tiles` template is versioned. On this day it was `https://tiles.openfreemap.org/planet/20261122_124456_pt/{z}/{x}/{y}.pbf`. The unversioned `https://tiles.openfreemap.org/planet/{z}/{x}/{y}.pbf` also answered 200, and is the fallback if TileJSON cannot be read. Zoom is 0–14. The layers we draw, from that TileJSON:

| Layer | Zoom | Fields used |
| --- | --- | --- |
| `place` | 0–14 | `class`, `name`, `name:latin`, `name:en`, `rank`, `capital` |
| `transportation` | 4–14 | `class`, `subclass`, `brunnel`, `layer`, `ramp` |
| `transportation_name` | 6–14 | `class`, `subclass`, `name`, `name:latin`, `name:en`, `ref` |
| `poi` | 11–14 | `class`, `subclass`, `name`, `name:latin`, `name:en`, `rank`, `indoor` |
| `building` | 13–14 | `render_height`, `render_min_height`, `hide_3d` |

`name:*` translations are in the protobuf key dictionary and are not kept. `class` on roads uses OpenMapTiles names: `minor` is the residential/unclassified street, not a separate `residential` value.

Tiles are gzip on the wire. Sizes below are `Content-Length` (gzip) and the decoded `.pbf`. "Kept" is the five layers above, before dropping clutter.

| View | z | x, y | gzip | pbf | Roads | Buildings | Places | POIs |
| --- | ---: | --- | ---: | ---: | ---: | --- | ---: | ---: |
| Rural Kansas (38.48, −100.9) | 4 | 3, 6 | 194 KB | 338 KB | 6 (motorway, trunk, ferry) | none | 317 (country, state, city) | none |
| Rural Kansas | 14 | 3599, 6291 | 13 KB | 19 KB | 18 | 1 feature, 496 rings, height 5 m | 1 town | 36 |
| Suburban Eden Prairie (44.854, −93.471) | 14 | 3938, 5903 | 44 KB | 62 KB | 52 | 2 features, 1186 rings, heights 5–11 m | 1 | 183 |
| Minneapolis downtown (44.978, −93.265) | 12 | 986, 1473 | 84 KB | 133 KB | 1683 | none (buildings start at z13) | 35 | 15 |
| Minneapolis downtown | 14 | 3947, 5895 | 147 KB | 245 KB | 823 | 186 features, 935 rings, height median 42 m, max 241 m, 30 `hide_3d` | 30 | 2620 |
| Manhattan (40.758, −73.986) | 14 | 4824, 6157 | 402 KB | 689 KB | 1099 | 1537 features, 4847 rings, height median 60 m, p90 170 m, max 444 m, 79 `hide_3d` | 30 | 6642 |

Two schema facts decide the mesh builder:

- Sparse tiles store hundreds of footprints as one multipolygon. Rings are split into footprints. They share that feature's `render_height`.
- Dense POI layers are large because of translated names, not because of coordinates. A Manhattan POI layer was 406 KB for 6642 points. Clutter classes (parking, bicycle parking, benches, bins, bollards, and similar) are dropped at decode, and what remains is capped per tile.

A resident cap of 32 tiles, with at most 4 downloads at once, keeps the worst case near 32 × 689 KB of protobuf if raw bytes were retained. The cache stores the decoded subset (integer tile coordinates, not ECEF) and drops unused translations. A full Manhattan decode of the five layers, after that filtering, is the memory budget the benchmark checks.

## How each layer is drawn

The same path runs on WebGL2 and WebGPU: Babylon `StandardMaterial` and `Mesh`, parented to the globe `worldRoot`. Vertex positions are float32 offsets from a float64 tile origin, because ECEF values around 6×10⁶ m do not survive float32. The parent transform is the floating origin, so a simulation shift moves the meshes without rewriting vertices.

Nothing is sampled or rebuilt on a frame whose camera, tiles, and terrain revision are unchanged. A download completion, a terrain revision, a settings change, or a camera move asks for a frame. While the camera is already moving, billboards are rewritten in that frame and do not ask for another.

**Labels** (`place` and `transportation_name`). Anchors are projected with the globe camera, including Panini. A screen-space grid keeps the higher-priority name (country, then city, then streets) and gives a small bonus to a name that was already shown, so a tiny camera move does not swap labels. Glyphs are drawn into one canvas atlas when the document has a 2D canvas. Quads face the camera. Street names appear only once the view is close enough that the z14 tiles actually contain them.

**Points of interest.** A category mark (a colored disc and a letter when a canvas is available, otherwise a colored quad), same declutter grid, same height sample. Each icon is its own pickable mesh. `metadata.poi` is a `PoiDescriptor`, so the existing point tracker follows a click, and `pickPointMetadata` / `hasPickablePointAt` already treat that metadata as a point rather than ground. Hover grows the icon and asks for a frame only when the hovered point changes.

**Roads.** Classed ribbons. Motorways and trunks from the high zooms; local streets and paths only when the view is close. Width is the real road width up close, and at least a couple of pixels when a highway is seen from far away, so it does not vanish. Bridges are lifted. Tunnels are darker and stay on the ground. A small lift plus material depth bias keeps the ribbon off the terrain without a per-frame depth write fight.

**Buildings.** Extruded footprints. `render_height` / `render_min_height` are meters. Missing heights become 8 m. `hide_3d` is skipped. The base is the sampled ground at each corner, then the wall goes up along the ellipsoid normal, so a footprint on a slope meets the ground instead of hanging at sea level. One tile is meshed per frame. Each vertex looks up a height field taken in one surface-query frame: 16×16 samples on a 2D basemap, 10×10 on Google Photorealistic 3D Tiles, where a raycast per vertex would stall the frame. Building meshes stay hidden on Google 3D Tiles unless **Buildings on Google 3D Tiles** is on. Google's mesh already has the buildings.

Terrain revisions rebuild one resident tile per frame, so a refining height grid pulls the overlay down onto it.

## Controls

On the **Basemap** tab, section **Vector overlays** (internal id `basemap` / `vector`):

| Label | Id | Default |
| --- | --- | --- |
| Roads | `map.vector.roads` | Off |
| Buildings | `map.vector.buildings` | Off |
| Labels | `map.vector.labels` | Off |
| Points of interest | `map.vector.pois` | Off |
| Label density | `map.vector.density` | Balanced |
| Buildings on Google 3D Tiles | `map.vector.buildingsOnPhotorealistic` | Off |

All four overlays off means no TileJSON request and no tile request. The same is true while the globe is suspended. Downloads report through the existing map byte counter.

## Order of work

1. TileJSON client, MVT decode, cache, and the label / POI overlay. This is the data path every later layer uses, and it is useful on its own.
2. Road ribbons and zoom filtering.
3. Extruded buildings, with Google 3D Tiles suppressing them by default.

The engine lands all three. The overlays stay off until someone turns them on, which is the check that they are worth the bandwidth.

## What the checks measured

A headless run of the Minneapolis z14 tile (`engine/tests/fixtures/openfreemap-minneapolis-z14.pbf`, 244,643 bytes on disk) decoded in 29 ms. After class filtering, clutter drops, and the per-tile caps, the kept tile is 157,824 bytes: 731 roads, 884 building footprints (rings split out of the 186 source features), 30 places, and 180 points of interest. Road ribbons for that tile stop at the 16,000-vertex budget (679,968 bytes of road plus building mesh data). With every overlay off, the client starts 0 fetches. With roads on and a close view, it holds 4 downloads in flight (1 TileJSON plus 4 tiles counted as 5 starts).
