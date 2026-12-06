# Procedural ocean

Status: implemented across 2D raster basemaps and Google Photorealistic 3D Tiles (2026-12-05) behind `map.ocean` (`surface` default, `flat` low-power flat depth-blend mode, `off` rollback), `map.ocean.coastBufferMeters` (`10 km` default, `0–100 km`), `map.ocean.minFetchDepthMeters` (`-100 m` ASL default, `0–500 m`), and `map.ocean.waterClarityMeters` (`40 m` default, `0–200 m`), upgraded with a streaming vector coastline SDF, static `foss-earth/ocean-data` bathymetry supertiles, and Beer–Lambert RGB underwater haze.
Implementation record: [Procedural ocean implementation plan](implementation/procedural-ocean-implementation.md).
Phase A & B specification: [Streamed Ocean Data, Bathymetry, and Beer–Lambert Water Haze](ocean-data-and-water-haze.md).
Measurements: [`engine/docs/performance/2026-12-05/procedural-ocean.md`](https://github.com/foss-earth/engine/blob/main/docs/performance/2026-12-05/procedural-ocean.md).
Date: 2026-11-04.

Open water leaves the basemap. A sea tile is drawn by a small shader on the
mesh the globe already has, and fine ocean downloads — 2D imagery atlas tiles,
fine elevation grids, and fine Google Photorealistic 3D `.glb` refinements —
are not fetched or built. Along coastlines and shallow underwater shelves, a streaming vector coastline SDF
and bathymetry pipeline (`foss-earth/ocean-data` static `4 × 4` supertiles with
automatic OpenFreeMap MVT `z ∈ {4, 6, 8, 10, 12}` fallback up to `25,000 km` ASL
and bundled `z = 2` bootstrap) drives a smooth per-pixel Beer–Lambert underwater
haze transition governed by `map.ocean.coastBufferMeters` (default `10 km`),
`map.ocean.minFetchDepthMeters` (default `100 m`), and `map.ocean.waterClarityMeters`
(default `40 m`), eliminating both blocky square tile staircases and orbital
archipelago pops at every camera altitude. The
shader exists to replace ocean tile work. It is not a second simulation of the
ocean.

On 2D raster basemaps draped on elevation, sea tiles drop out of the imagery
atlas and stop splitting past the ellipsoid cell sagitta (where
[Hybrid map rendering](hybrid-map-rendering.md) says every leaf has one imagery
owner, a sea tile is the case with none). On Google Photorealistic 3D Tiles,
eligible tile bounding volumes are classified against the shared coastline SDF
(or lazily fetched `z = 5` Mapterhorn tiles when no coastline runtime is
attached): verified open-ocean tiles clamp their geometric error to cell sagitta
so traversal stops at coarse `.glb` levels, coastal tiles blend smoothly along
the vector coastline via `TERRAIN_OCEAN_MASK`, and `OceanSurfaceMaterialPlugin`
replaces open-ocean albedo with a uniform lit sea colour under the terrain light
plugin.

## Intended result

With any map provider selected (Google Photorealistic 3D Tiles or a 2D raster
basemap), open water beyond the coastline (plus the configurable
`map.ocean.coastBufferMeters` safety margin, default `10 km`) stops refining into
fine ocean tiles at every altitude — including zoomed-out coastal and orbital
views — and transitions smoothly across the curved vector shoreline to a uniform
sea-level surface lit by the same Sun and sky as the ground. Land, coasts, tiny
oceanic islands/atolls, and inland lakes keep today's 3D tiles / photographs and
today's mesh error. Turning `map.ocean` (**Basemap → Source → Ocean surface**)
off restores today's selection live on every map provider.

The campus tour and an inland flight gain nothing and pay nothing (0 MVT
coastline fetches deep inland). The saving is an over-water or zoomed-out
coastal view, and it is largest on a provider that keeps publishing fine tiles
after the water has stopped changing (Google 3D Tiles, OpenStreetMap, USGS
regional ocean tiles, and AWS Terrarium).

## What was measured

On 4 November 2026 one tile was fetched for each place below and decoded with
the Terrarium formula the engine already uses,
`(R * 256 + G + B / 256) - 32768`. Mapterhorn tiles are 512² WebP. AWS and the
imagery tiles are 256². Heights are metres.

| Place | Source | Tile | Bytes | Heights |
| --- | --- | --- | --- | --- |
| Pacific, 30° N, 150° W | Mapterhorn | z4 and z5 | 52 | every sample 0 |
| Pacific | Mapterhorn | z6 through z13 | 404 | no tile |
| Pacific | USGS Imagery Topo (the default basemap) | z1–z8 | 3–29 KB JPEG | image exists |
| Pacific | USGS Imagery Topo | z0 and z9–z13 | 404 | no tile |
| Minneapolis | USGS Imagery Topo | z12 | 30 KB JPEG | image exists |
| Pacific | OpenStreetMap | z4–z13 | 103 | a tile at every level |
| Pacific | AWS Terrarium | z5 | 90 KB | −6490 to −1831, every sample negative |
| Pacific | AWS Terrarium | z8, z12 | 144 KB, 90 KB | bathymetry continues |
| IJsselmeer centre | Mapterhorn | z12 | 52 | every sample 0 |
| Lake Michigan | Mapterhorn | z12 | 54 | every sample 177 |
| Lake Superior | Mapterhorn | z10 | — | every sample 183 |
| Caspian | Mapterhorn | z10 | — | every sample −28 |
| Schiphol | Mapterhorn | z12 | — | −10 to 7.5, a few samples at 0 |
| Maldives | Mapterhorn | z8 | — | 99.9% of samples 0, maximum 12 |
| Netherlands, coarse | Mapterhorn | z5 | 112 KB | −238 to 990, mixed |

USGS Imagery (without the topo overlay) matched the topo result over this
Pacific point: tiles through z8, 404 from z9. The default elevation source is
Mapterhorn. AWS is the other source in
[`terrainGrid.ts`](https://github.com/foss-earth/engine/blob/main/src/terrain/terrainGrid.ts).

## What the globe does with that

Imagery selection refines a tile until its projected pixels are fine enough.
The test is the footprint, in
[`imagerySelector.ts`](https://github.com/foss-earth/engine/blob/main/src/terrain/imagery/imagerySelector.ts).
A blue tile and a city tile of the same size are the same amount of work.
Each atlas slot is a 288² RGBA page with its mips, 442,368 bytes, from
`SLOT_BYTES` in
[`loading.ts`](https://github.com/foss-earth/engine/blob/main/src/settings/catalogue/loading.ts).
An OpenStreetMap ocean tile is 103 bytes on the wire and a full slot after
decode. The fragment shader samples the page table and the atlas with
explicit derivatives
([`imageryMaterialPlugin.ts`](https://github.com/foss-earth/engine/blob/main/src/babylon/imagery/imageryMaterialPlugin.ts)).
A missing page is already a flat colour, `rgb(0.16, 0.18, 0.2)`, unlit by
any water model.

Terrain selection refines a tile while its geometric error, in pixels,
exceeds the target. That error is a quarter of the vertex spacing, which is
the allowance Cesium uses for a heightmap whose heights between vertices are
not yet known
([`terrainTileErrorMeters`](https://github.com/foss-earth/engine/blob/main/src/terrain/terrainSelector.ts)).
It does not read the height range. At the equator, with the default 64
segments and `WGS84_A` of 6,378,137 m:

| Level | Tile width | Vertex spacing | Error used today | Sagitta of one cell on the ellipsoid |
| --- | --- | --- | --- | --- |
| 5 | 1,252 km | 19.6 km | 4,892 m | 7.5 m |
| 8 | 157 km | 2.45 km | 611 m | 0.12 m |
| 16 | 611 m | 9.6 m | 2.4 m | 2 mm |

Level 16 is the default finest terrain level. A loaded grid that is exactly
flat has a real miss of about the sagitta, so the selector is refining a
plane as though a ridge of hundreds of metres might sit between the vertices.

A failed elevation request does not draw the failed child. The comment in
[`createRasterTilesRuntime.ts`](https://github.com/foss-earth/engine/blob/main/src/babylon/createRasterTilesRuntime.ts)
is "the coarse surface stays displayed; only the failed detail is requested."
Over the open Pacific, Mapterhorn and USGS already 404, so the drawn mesh and
the drawn photographs stop early. The selector does not know the server has
nothing finer. While the view is over that water it still measures those
leaves, and the runtime still asks for them until a missing record or a retry
backoff says to wait. A source that answers, OpenStreetMap at every zoom and
AWS Terrarium with a real bathymetric grid, never hits that stop. The mesh
then follows the seabed. On AWS the Pacific tile at z5 is already 2 to 6 km
below sea level, and the flight's ground query reads that mesh.

The published frame profiles do not measure this. The 21 October audit's
phone drag is the Minneapolis tour. Imagery selection there is about 42 ms
of main thread per second, terrain selection and new meshes about 23 ms, and
the raster update is the large surrounding cost. Those numbers are a land
view. An ocean change is not allowed to cite them as its own speedup.

## Where a speedup is real

The saving is requests, decodes, atlas slots, selection nodes, and meshes
that the sea test declines to create. It scales with how long the providers
keep answering.

- **Zoomed-out coastal and orbital views (Phase 3 vector coastline SDF).**
  Whole-tile elevation classification previously failed at zoomed-out altitudes
  because coarse tiles straddling a coast stayed entirely on imagery and left
  jagged square tile staircases. With the bundled `z = 2` global coastline and
  streamed OpenFreeMap MVT detail (`z ∈ {6, 8, 10, 12}`), far-ocean tiles skip
  imagery immediately at every altitude (−88.2% imagery detail requests over
  Cape Canaveral at 135 km ASL; −94.8% over orbital Pacific at 800 km ASL with
  0 MVT fetches) while coastal tiles transition smoothly along the curved
  shoreline.
- **Google Photorealistic 3D Tiles over water.** Coarse ocean tiles advertise
  kilometre-scale `geometricError` and curved OBBs that put low-altitude
  cameras inside the box (`error = Infinity`), driving deep `.glb` refinement
  down to level 12 over empty sea. Clamping verified open-ocean tiles to cell
  sagitta and sea-level distance cuts visible `.glb` leaves by 83%–88%.
- **OpenStreetMap over water.** A tile at every level, 103 bytes of flat
  colour, one atlas slot and one of the sixteen concurrent requests each.
  This is the imagery case to measure.
- **AWS Terrarium over deep water and shallow coastal shelves.** About 90–140 KB
  of bathymetry at every level sampled, and a mesh refined to the finest terrain
  level because the geometric error never looks at the range. With the coastline
  SDF, shallow coastal bathymetry pixels inside the ocean mask also flatten to
  `0 m` while preserving dry below-sea-level land.
- **Mapterhorn plus USGS over the open Pacific.** Fine tiles already 404.
  The remaining win is the coarse pages (z8 and above still decode into full
  slots), the selection walk, and the retries for levels the server does not
  have.
- **A constant lake, such as Michigan at 177 m.** The photograph is worth
  keeping. Both the vector coastline (`class = ocean` only) and the DEM fallback
  restrict sagitta coarsening to ocean tiles so coarse meshes never trip the
  atlas page-table depth cap (`patch.z + 6`) and blur imagery on flat land or
  freshwater lakes.

A view of Minneapolis, the campus tour, and any tile that contains land stay
on the current numbers. That is an acceptance check, not a hope.

## Classification

In the shipped runtime (`createGlobeRuntime`), a shared `CoastlineRuntime`
builds a global `512 × 512` wrapped SDF from 16 bundled `z = 2` OpenFreeMap MVT
ocean tiles and streams higher-resolution OpenFreeMap MVT detail (`z ∈ {6, 8, 10, 12}`)
near shorelines. Each tile's Mercator bounds are classified against the SDF and
`map.ocean.coastBufferMeters` (with conservative latitude scaling and a
1.5-texel safety margin) into three modes:

- `"ocean"`: strictly beyond `coastBufferMeters` from all land; skips imagery /
  fine `.glb` refinement and coarsens terrain to cell sagitta.
- `"coastal"`: straddles the shoreline or buffer band; loads normal basemap
  imagery / 3D tiles and applies `TERRAIN_OCEAN_MASK` per-pixel in the fragment
  shader along the smooth vector shoreline.
- `"land"`: strictly inland; zero ocean shader cost.

When a caller instantiates a tile runtime without `CoastlineRuntime`, it falls
back cleanly to the elevation-grid classifier (`isSeaSample`: `h === 0 || h < -450`,
requiring `z >= 5` on Mapterhorn / `z >= 6` on AWS Terrarium).

## Flat ground, including water that keeps its photograph

When a tile is classified as `"ocean"`, its geometric error is the sagitta of
one mesh cell on the ellipsoid, not a quarter of the vertex spacing. Splitting
stops once that sagitta is inside the pixel target. Non-sea constant tiles
(such as Lake Michigan at `177 m` or Schiphol at `−4 m`) intentionally keep
standard terrain refinement so imagery page-table binding (`patch.z + 6`) never
caps their basemap sharpness.

Land with relief keeps today's error bit for bit. The selector's pinned
digests change only for views that contain a sea tile.

## The surface

Sea is drawn with the terrain patches that remain, at height 0. On Mapterhorn
those samples are already 0, so a ground query there does not move. On AWS the
drawn surface and the ground query over ocean pixels become 0 instead of the
seabed depth. There is no second globe under the land; sea and coastal tiles
never add a draw call.

The fragment colour is each basemap's ocean colour written where the imagery
plugin writes `baseColor` (or linearised `surfaceAlbedo` on Google 3D Tiles
`PBRMaterial`s), then shaded by the existing terrain-light plugin
([`terrainLightPlugin.ts`](https://github.com/foss-earth/engine/blob/main/src/babylon/imagery/terrainLightPlugin.ts)).
The night-light map is omitted on `TERRAIN_OCEAN` patches and attenuated by
`(1.0 - terrainOceanMaskFactor)` on `TERRAIN_OCEAN_MASK` coastal patches.

These remain outside this version, because each one spends the frame time the
skip just recovered:

- An FFT or Tessendorf spectrum, a compute pass, or a texture rebuilt every
  frame.
- A reflection camera, a refraction pass, or screen-space reflections.
- Per-pixel noise with several octaves across the ocean.
- Vertex waves (deferred unless a profile shows spare budget against removed
  meshes).

## Settings and the hybrid basemap

All four ocean controls live in **Basemap → Source** (tab ID `"basemap"`):

- `map.ocean` (**Ocean surface**): `surface` (`Sea-level surface`, default),
  `flat` (`Flat (low power)`, flat `0 m` ASL ocean with the same tile culling,
  coastline buffer, fetch depth, and depth-based colour blending without 3D
  Beer–Lambert water haze, Fresnel, or gamma round-trips), or `off` (`Map
  tiles`, instant live rollback across Google 3D Tiles and 2D basemaps).
- `map.ocean.coastBufferMeters` (**Coastline buffer**): `0–100,000 m` (step
  `1,000 m`, default `10,000 m`), live-adjustable offshore safety distance past the
  vector coastline where basemap imagery and 3D tiles remain loaded before
  transitioning smoothly to the procedural ocean surface.
- `map.ocean.minFetchDepthMeters` (**Ocean fetch depth**): `0–500 m` (step
  `10 m`, default `100 m`), seabed depth cutoff below sea level where shallow
  underwater shelves, reefs, and carbonate banks remain loaded and blend through
  water haze before deeper open ocean is culled.
- `map.ocean.waterClarityMeters` (**Water clarity**): `0–200 m` (step `5 m`,
  default `40 m`), Beer–Lambert RGB optical absorption length (`0 m` disables
  haze for a crisp shoreline/depth cut).

Sea tiles are not assigned to either imagery source. Coastal tiles keep their
normal basemap photograph inside the land + buffer area and transition smoothly
at the pixel level outside it.

## Acceptance

No speedup is claimed until it is measured the way
[Performance](../performance.md) measures a change: interleaved runs, a
control, and the existing counters (imagery requests, atlas slots and bytes,
selection nodes, terrain leaves, elevation requests, mesh commits, MVT
coastline fetches, and Google 3D Tile leaves).

Views:

1. Minneapolis, or the campus tour, at the current detail. With `surface`
   and with `off`, the imagery plan, terrain leaves, and Google 3D Tile leaves
   match, with `0` MVT coastline fetches.
2. OpenStreetMap over the Pacific point above. Imagery requests and atlas bytes
   for sea leaves drop sharply; land leaves still request normally.
3. AWS Terrarium over deep ocean and shallow coastal shelves. Elevation
   requests stop once open-ocean tiles are classified sea, and both deep and
   shallow coastal ocean pixels flatten to `0 m` while preserving dry polders.
4. Mapterhorn plus USGS Imagery Topo over the open Pacific and zoomed-out Cape
   Canaveral (`135 km ASL`). Coarse sea pages and retries disappear; zoomed-out
   coastal views cut imagery detail requests by ~88% with smooth curved
   shorelines.
5. Lake Michigan. The photograph stays at full resolution.
6. Schiphol and the Maldives / small oceanic atolls. Both stay on the basemap;
   surrounding open-ocean tiles coarsen while islands stay at full detail.
7. Google Photorealistic 3D Tiles over the Pacific (1 km, 10 km, 100 m
   wave-skim, `robustOrbitLOD`) and coastal views. Visible `.glb` leaves drop
   sharply over open water and transition smoothly along the vector coastline.

Pixels on land are unchanged. Pixels on sea are allowed to change, and they
are pinned only after the reflectance is accepted. The sky's single ground
albedo is unchanged; the atmosphere is not recomputed per surface.

## Order of work

1. The sea test and the constant-grid error, behind `map.ocean`, with the
   land digest as the guard. Measure views 1, 3, and 5 before writing a
   shader. (Done)
2. Skip imagery for sea tiles and write the lit reflectance. Measure view 2
   and view 4. (Done)
3. Extend the same `map.ocean` control and lit sea shader to Google
   Photorealistic 3D Tiles. Measure view 7. (Done)
4. Add the streaming vector coastline SDF (`globalCoastline` + OpenFreeMap MVT
   detail), per-pixel `TERRAIN_OCEAN_MASK` shader transition, and live
   `map.ocean.coastBufferMeters` setting across both 2D raster basemaps and
   Google 3D Tiles. Measure zoomed-out coastal and orbital views. (Done)
5. Revisit vertex waves only with a profile that shows spare budget against
   the meshes removed in steps 1–4.
