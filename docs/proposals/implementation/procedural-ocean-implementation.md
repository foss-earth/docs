# Procedural ocean implementation plan

Status: implemented and verified across both 2D raster basemaps and Google Photorealistic 3D Tiles, including Phase 3 Streaming Vector Coastline SDF, Phase A direct tab IDs / 100 km buffer / orbital streaming, and Phase B `foss-earth/ocean-data` bathymetry + Beer–Lambert RGB water haze (2026-12-05).
Design proposals: [Procedural ocean](../procedural-ocean.md), [Streamed Ocean Data, Bathymetry, and Beer–Lambert Water Haze](../ocean-data-and-water-haze.md).
Measured results: [`engine/docs/performance/2026-12-05/procedural-ocean.md`](https://github.com/foss-earth/engine/blob/main/docs/performance/2026-12-05/procedural-ocean.md).

## Goal

Eliminate ocean tile downloads, atlas slot allocations, page-table blocks, fine terrain splits, fine Google 3D `.glb` refinements, and deep-ocean elevation requests over open ocean across **all map providers** — both **2D raster basemaps** (`createRasterTilesRuntime`) and **Google Photorealistic 3D Tiles** (`createTilesRuntime`) — at **every camera altitude** (from orbital to street level), while replacing blocky tile-boundary transitions with a smooth per-pixel vector coastline + Beer–Lambert underwater haze transition driven by customizable offshore buffer (`map.ocean.coastBufferMeters`, default `10 km`, max `100 km`), seabed fetch depth (`map.ocean.minFetchDepthMeters`, default `-100 m` ASL), and water clarity (`map.ocean.waterClarityMeters`, default `40 m`). No added draw calls, no second globe mesh.

## Architecture and implemented changes

### 1. Streaming vector coastline SDF, `foss-earth/ocean-data`, and bathymetry (`engine/src/terrain/coastline/`, `engine/src/babylon/imagery/coastlineTexture.ts`, `foss-earth/ocean-data`)

Replaces whole-tile boolean coastlines with a continuous signed distance field (positive in ocean, negative on land, zero at shoreline) paired with an aligned `256 × 256` bathymetry depth grid:

- **Binary `FODI` / `FODC` / `FODB` codecs (`oceanDataFormat.ts`, `ocean-data/scripts/codec.mjs`):**
  - `FODI` (`index.bin`): global `z = 8` (`256 × 256`) 2-bit quadtree index (`DEEP_OCEAN`, `INLAND`, `COASTAL`, `SHALLOW_OPEN_OCEAN < 500 m`) plus dataset `maxCoastZoom` / `maxBathyZoom` tier ceilings (`16,396 B` raw, `~5 KB` gz global).
  - `FODC` (`coast/z{z}/{sx}/{sy}.fodc`): `4 × 4` delta-varint coastline supertiles (`z ∈ {4, 6, 8, 10, 12}`), rejecting non-canonical 5-byte varints and validating header `(zoom, sx, sy, span)`.
  - `FODB` (`bathy/z{z}/{sx}/{sy}.fodb`): `4 × 4` quantized non-linear `Uint8` bathymetry supertiles (`z ∈ {4, 6, 8}`, `64 × 64` samples/tile; `0.5 m` precision to `90 m`, `5 m` to `390 m`, `200 m` to `3,190 m`, `255 = 4,000 m`), collapsing uniform tiles to 2 bytes.
- **Standalone static GH Pages repository (`foss-earth/ocean-data/`):** build pipeline (`scripts/build-ocean-data.mjs`), dataset integrity & byte-budget verifier (`scripts/verify-ocean-data.mjs`), and automated GitHub Pages workflow (`.github/workflows/pages.yml`). Sample build covers Hawaii (all 8 main islands, including analytic fallback rings so sub-cell islands like Niihau and Kauai are never lost at `z = 4` / `z = 6`), Great Bahama Bank, and Cape Canaveral (`233.5 KB` raw / `30.9 KB` gz total).
- **Minimal MVT v2 protobuf fallback decoder (`mvtOcean.ts`):** zero-dependency decoder extracting `water[class=ocean]` (OpenMapTiles) or `ocean` (Shortbread) polygons, preserving island interior rings, ignoring freshwater lakes/rivers, breaking after the first ocean-bearing layer to prevent dual-layer XOR inversion, and normalizing `extent > 16384` to `4096`.
- **Exact 2D Euclidean Distance Transform (`coastlineSdf.ts`):** Felzenszwalb–Huttenlocher exact linear-time 2D EDT (`computeCoastlineSdf` and `computeCoastlineSdfCropped`) with horizontal antimeridian wrapping (`wrapX = true` for global map), R8 encoding (`127.5` zero level, `±64` texels max range), conservative min/max region queries (`sampleSdfRange`), and bilinear point queries (`sampleSdfPoint`).
- **Bundled `z = 2` global coastline (`globalCoastline.ts`, `engine/scripts/build-global-coastline.mjs`):** 16 bundled `z = 2` OpenFreeMap MVT ocean tiles (~60 KB raw) used as instant offline/fallback bootstrap before streamed `FODI` / `z = 4` / `z = 6` tiles arrive.
- **Zoom-adaptive streaming store (`coastlineStore.ts`):**
  - Supports `oceanDataBaseUrl` (`FODI` + `FODC` + `FODB`) with automatic fallback to OpenFreeMap MVT (`https://tiles.openfreemap.org/planet`) when unset or unreachable.
  - Streams `z ∈ {4, 6, 8, 10, 12}` up to `DETAIL_STREAM_MAX_ALT_METERS = 25,000 km` ASL (`z = 6` up to `1,500 km` ASL, eliminating the Hawaii `849 km` orbital pop completely; `z = 4` up to orbital space) into a sliding `4 × 4` detail window (`512 × 512` SDF computed from a `640 × 640` padded occupancy grid with a 64-texel halo and polar-edge row clamping).
  - Stamps arriving `z = 4` and `z = 6` tiles into the global `512 × 512` SDF with `globalZ6Stamped` and `globalFodiStamped` guards so coarser arrivals never overwrite finer detail.
  - Tracks per-texel bathymetry validity (`detailDepthValidGrid`) alongside `detailDepthGrid` (`256 × 256`), skipping redundant depth rebuilds on FODC-only or stale panned-away FODB arrivals, and sampling partial/antimeridian window overlaps cleanly in `sampleMinDepthMeters`.
  - Synthesizes only strictly homogeneous pure-inland or pure-ocean/abyssal supertiles from `FODI` (always fetching mixed `INLAND + OCEAN` supertiles), clamps fetch zooms to FODI `maxCoastZoom` / `maxBathyZoom`, schedules 1-tile FODC EDT halo after interior slots, and guards all async completions (`index.bin`, `FODC`, `FODB`, MVT) with per-request `Symbol` tokens and `AbortController`.
- **GPU texture bridge (`coastlineTexture.ts`):** owns `CoastlineStore` plus three lazily created RGBA8 `RawTexture`s (`globalTexture` `512 × 512`, `detailTexture` `512 × 512`, `detailDepthTexture` `256 × 256` with premultiplied `R = valid ? depth : 0, G = validMask`), updates only on dirty revisions, and recovers cleanly from WebGPU/WebGL device loss via `resetGpuResources()`.

### 2. Pure ocean classification and flat-tile error (`engine/src/terrain/ocean.ts`)

Single source of truth for DEM-based fallback sea detection, AWS bathymetry flattening, flat-region detection, and curved-cell error:

- `SEA_FLOOR_METERS = -450`: deeper than the Dead Sea; matches [Procedural ocean](../procedural-ocean.md).
- `isSeaSample(height: number): boolean`: `height === 0 || height < SEA_FLOOR_METERS`. `NaN` returns `false` (treated as land).
- `isAllSeaGrid`, `seaLevelGrid`, `oceanPatch`, `regionLevel`, `flatTileErrorMeters`, and `DEFAULT_OCEAN_COLOR = [0.06, 0.15, 0.28]` remain intact as the fallback when no `CoastlineRuntime` is supplied and for non-coastline terrain flattening.

### 3. Reverse band lookup (`engine/src/terrain/terrainLoader.ts`)

- Maintains a `WeakMap<TerrainGrid, TerrainGrid>` (`bandSources`) mapping sliced edge/corner neighbour bands back to their full source grids via `neighborBandSource(grid)`.

### 4. Terrain & imagery selector sea skip (`terrainSelector.ts`, `imagerySelector.ts`, `imageryBinding.ts`, `createImageryRuntime.ts`)

- `terrainSelector.ts`: optional `flatFor?(tile)` substitutes ellipsoid cell sagitta (`sagittaMeters`) for default heightmap spacing error on verified sea tiles while leaving land digests bit-identical.
- `imagerySelector.ts`: sea leaves terminate immediately with `sea: true`, `presumedMissing: true`, `pages: 0` (never consuming `maxPages` or pinning slots).
- `imageryBinding.ts` & `createImageryRuntime.ts`: exclude sea leaves from demand, display build, fallback accounting, and loaded-detail distribution (`isExcluded`).

### 5. Ocean surface, coastal mask & Beer–Lambert water haze plugin (`engine/src/babylon/imagery/oceanSurfacePlugin.ts`, `imageryMaterialPlugin.ts`, `terrainLightPlugin.ts`)

Supports both `StandardMaterial` (2D raster basemaps) and unlit `PBRBaseMaterial` (Google 3D Tiles) across WebGPU (WGSL) and WebGL2 (GLSL):

- Priority `250` — runs after `ImageryAtlasMaterialPlugin` (`200`) and before `TerrainLightMaterialPlugin` (`300`) and `TerrainRegionHighlight` (`400`).
- Defines `TERRAIN_OCEAN` (whole-tile uniform sea) and `TERRAIN_OCEAN_MASK` (per-pixel SDF + bathymetry Beer–Lambert water haze) with one fixed UBO layout (`oceanColor`, `oceanEarthCenter`, `oceanAxisX`, `oceanAxisY`, `oceanAxisZ`, `oceanDetailWindow`, `oceanCameraPos`, `oceanWaterParams`) and three fixed samplers (`oceanGlobalSdf`, `oceanDetailSdf`, `oceanDetailDepth`) across all three modes (`"land"`, `"coastal"`, `"ocean"`).
- **Floating-origin ECEF → geodetic Mercator `(u, v)` & premultiplied depth decode:** transforms `vPositionW` via the world root inverse basis uniforms, samples `oceanGlobalSdf`, `oceanDetailSdf`, and `oceanDetailDepth` (explicit `textureSampleLevel(..., 0.0)` in WGSL), recovers exact premultiplied bathymetry via `bathyTex.r / max(bathyTex.g, 1e-4)` with `bathyAvail = hasBathy * detailWeight * bathyTex.g`, and computes RGB Beer–Lambert transmittance + Schlick Fresnel (`F0 = 0.02`) multiplied by `keepEnv = max(1 - bufCut, depthKeep)`. When `waterClarityMeters <= 0.01`, returns crisp `keepEnv` directly so CPU and GPU agree on `minFetchDepthMeters`.
- **2D raster (`StandardMaterial`):** linearises `oceanColor` and `baseColor` via `DISPLAY_GAMMA`, blends with `terrainOceanBlend.rgb`, and re-encodes at `CUSTOM_FRAGMENT_UPDATE_DIFFUSE`; unfreezes frozen materials when entering `"coastal"` mode; `ImageryAtlasMaterialPlugin` skips page-table and atlas sampling under `!defined(TERRAIN_OCEAN)`.
- **Google 3D Tiles (`PBRBaseMaterial`):** linearises `oceanColor` with `DISPLAY_GAMMA` and blends `surfaceAlbedo` with `terrainOceanBlend.rgb` at `CUSTOM_FRAGMENT_BEFORE_LIGHTS`.
- **Night lights (`terrainLightPlugin.ts`):** disables `TERRAIN_NIGHT_LIGHTS` completely on `TERRAIN_OCEAN` tiles, and attenuates coastal night lights by `(1.0 - terrainOceanMaskFactor)` on `TERRAIN_OCEAN_MASK` tiles.

### 6. Per-basemap ocean colours (`engine/src/map/rasterBaseMaps.ts`)

Optional `oceanColor?: readonly [number, number, number]` (display-encoded 0–1 RGB) added to `RasterBaseMapSource`, measured from live tiles on 2026-12-05:

| Source | `oceanColor` (RGB 0–1) | Basis |
| --- | --- | --- |
| `usgs-imagery` | `[0.06, 0.15, 0.28]` | Midpoint of open Pacific z5 (`3,3,22`) and offshore California z8 (`23,49,91`) |
| `usgs-imagery-topo` | `[0.06, 0.15, 0.28]` | Same photographic imagery base |
| `usgs-topo` | `[0.65, 0.82, 0.96]` | Between open Pacific z5 (`113,170,232`) and coastal z8 (`188,230,255`) |
| `osm-standard` | `[0.6667, 0.8275, 0.8745]` | Exact OSM Carto ocean `#aad3df` (`170,211,223`) |
| `carto-positron` | `[0.8314, 0.8549, 0.8627]` | CARTO Positron water `#d4dadc` |
| `carto-dark-matter` | `[0.1490, 0.1490, 0.1490]` | CARTO Dark Matter water `#262626` |
| `open-topo-map` | `[0.02, 0.365, 0.62]` | Coastal z9 OpenTopoMap ocean (`5,93,158`) |

### 7. Settings & direct tab IDs (`engine/src/settings/catalogue/map.ts`, `app/`, `0sfs/fly/`, `UMN-VR/app/`)

Added to `MAP_SOURCE_PARAMETERS` (tab ID `"basemap"` → **Basemap**, section **Source**):

- `map.ocean` (**Ocean surface**): `choice` (`surface` = `Sea-level surface` default, `off` = `Map tiles` instant rollback), `appliesLive: true`.
- `map.ocean.coastBufferMeters` (**Coastline buffer**): `number` (`0–100,000 m`, step `1,000 m`, default `10,000 m`), `appliesLive: true`.
- `map.ocean.minFetchDepthMeters` (**Ocean fetch depth**): `number` (`0–500 m`, step `10 m`, default `100 m`), `appliesLive: true`.
- `map.ocean.waterClarityMeters` (**Water clarity**): `number` (`0–200 m`, step `5 m`, default `40 m`), `appliesLive: true`.

Direct 1:1 tab IDs match visible UI labels across all repositories (`"basemap"` → **Basemap**, `"map"` → **Map**, `"settings"` → **Settings**), removing `FOSS_EARTH_TAB_LABELS` indirection and the mismatch table in `docs/docs/agent-start.md`.

### 8. 2D raster, Google 3D Tiles, and globe runtime wiring (`createRasterTilesRuntime.ts`, `createTilesRuntime.ts`, `createGlobeRuntime.ts`, `app/src/app/`)

- `createGlobeRuntime.ts` creates one shared `CoastlineRuntime` (forwarding `oceanDataBaseUrl` from `app/src/app/createGlobeApp.ts` and `browserRuntime.ts`), updates it on every frame with camera geodetic position and live ocean settings, publishes `OceanCoastlineState` on the scene, handles WebGPU/WebGL device loss/restoration in a single consolidated lifecycle handler after `navigation.end("device-lost")`, and pauses streaming when `map.ocean === "off"` or suspended.
- `createRasterTilesRuntime.ts` classifies tiles via `coastline.classifyTile(z, x, y, coastBufferMeters(), minFetchDepthMeters())`, flattens negative shallow-shelf bathymetry on ocean points via `flattenCoastlinePatch`, supports both atlas and legacy per-tile imagery paths, and responds live to `map.ocean`, `map.ocean.coastBufferMeters`, `map.ocean.minFetchDepthMeters`, and `map.ocean.waterClarityMeters`.
- `createTilesRuntime.ts` classifies eligible Google 3D Tile bounds via `coastline.classifyMercatorBounds(..., coastBufferMeters, minFetchDepthMeters)` into `"ocean"`, `"coastal"`, or `"land"` (hemisphere roots stay `"coastal"`), clamping verified `"ocean"` tiles to conservative cell sagitta (`googleOceanTileErrorMeters`) and sea-level distance floor while shading coasts smoothly with Beer–Lambert water haze.

## Verification and measured results

1. **Unit and integration tests:**
   - `engine`: `oceanDataFormat.test.ts` (11/11), `oceanDataStreaming.test.ts` (16/16), `coastlineOcean.test.ts` (19/19), `ocean.test.ts` (22/22), `googleOcean.test.ts` (11/11), `MapCachePanel.test.tsx` (10/10) — **89/89 PASS**; `npm run build && npm run test:consumer` **PASS**.
   - `ocean-data`: `npm run build:sample && npm run verify` **PASS** (verified path-vs-header coordinates, FODI tier caps, and preservation of all 8 Hawaiian islands across `z = 4, 6, 8`).
   - `app`: `catalogue.test.ts`, `WindowOverlay.test.tsx`, `src/share/` — **49/49 PASS**.
   - `UMN-VR/app`: `shell.test.ts`, `overviewMap.test.ts` — **26/26 PASS**.
   - `docs`: `npm run test:source` — **15/15 PASS**.
2. **Adversarial red-team convergence:**
   - Phase 1 (2D raster basemaps): 3 passes → **PASS 3 CLEAN**.
   - Phase 2 (Google Photorealistic 3D Tiles): 4 passes → **PASS 4 CLEAN**.
   - Phase 3 (Streaming Vector Coastline SDF + legacy/coastal hardening): 4 passes → **PASS 4 CLEAN**.
   - Phase A + Phase B (tab rename, 100 km buffer / 64-texel SDF, orbital `z = 4/6` streaming, `foss-earth/ocean-data` binary codecs + GH Pages generator, premultiplied `RG` bathymetry, Beer–Lambert water haze, `-100 m` fetch cutoff): 3 independent passes found and fixed 25 issues (16 Pass 1 + 8 Pass 2 + 1 Pass 3 duplicate lifecycle handler) → **PASS 3 CLEAN**.
3. **Benchmarks (headless `NullEngine`, `map.ocean = "off"` → `"surface"`):** full tables and reproduction steps in [`engine/docs/performance/2026-12-05/procedural-ocean.md`](https://github.com/foss-earth/engine/blob/main/docs/performance/2026-12-05/procedural-ocean.md):
   - **Cape Canaveral zoomed-out (`135 km ASL`, `ocean-data`, `buf = 10 km`, `depth = -100 m`):** `5` HTTP requests (`4.94 KB gz`, −72% requests vs 18 MVT tiles), `leaves 76 → 64`, `demReq 98 → 82`, `imgDetail 102 → 59` (shallow shelf preserved for water haze, deep Atlantic culled; `102 → 12` / −88.2% at `buf = 0 m, depth = 0 m`).
   - **Hawaii (`849 km ASL`, `ocean-data`, `buf = 10 km`):** stays on streamed `z = 6` (`7` reqs, `1.34 KB gz`, `bathy = true`), completely eliminating the `600 km` orbital pop.
   - **Great Bahama Bank (`135 km ASL`, `ocean-data`, `buf = 0 m`):** `depth = -100 m` promotes `+69` shallow carbonate bank imagery tiles (`30 → 99`) for Beer–Lambert water haze while keeping deep Atlantic & Tongue of the Ocean culled (`6` reqs, `14.60 KB gz`).
   - **Orbital Pacific (`800 km ASL`, `ocean-data`, `buf = 10 km`):** leaves **−56.3%** (`64 → 28`), DEM requests **−59.0%** (`83 → 34`), imagery detail requests **−97.4%** (`153 → 4`), `1.09 KB gz`.
   - **Google Photorealistic 3D Tiles (Pacific 1 km / 10 km / `robustOrbitLOD`):** visible `.glb` leaves **−83.3% to −87.5%** (`32 → 4`, `24 → 4`), max depth `12 → 2..3`, wave-skim `100 m` error `∞ → 10.37 px`.
   - **2D open ocean (OSM / AWS / Mapterhorn+USGS):** imagery detail requests **−88.9% to −100%**, pinned atlas pages **−45.5% to −84.4%** (up to ~47.8 MB freed), page-table blocks **−100%**, terrain triangles **−40.3% to −62.6%**.
   - **Inland & non-sea controls (Minneapolis, Lake Michigan, Schiphol, Maldives):** **0% change** across terrain leaves, DEM requests, imagery requests, and **0 coastline fetches** inland.

## Known limitations and risks

- **Dataset deployment & automatic fallback:** until a full global ETOPO 2022 + OSM build is published to GitHub Pages and wired as the default `oceanDataBaseUrl`, clients fall back seamlessly to OpenFreeMap MVT (`z ∈ {4, 6, 8, 10, 12}`) with bundled `z = 2` bootstrap and SDF-derived continental-shelf water haze.
- **Rollback:** setting `map.ocean` (**Ocean surface**) to `"off"` (**Map tiles**) in **Basemap → Source** restores legacy terrain, imagery, and Google 3D Tiles selection live without reload.
