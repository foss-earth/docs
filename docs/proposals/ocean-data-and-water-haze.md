# Streamed Ocean Data, Bathymetry, and Beer–Lambert Water Haze

Status: implemented and verified (Phases A and B, 2026-12-05; Red-Team Pass 3 CLEAN).
Related: [Procedural ocean](procedural-ocean.md), [Procedural ocean implementation plan](implementation/procedural-ocean-implementation.md).

## Problem statement

Live testing of Phase 3 over Hawaii exposed three remaining gaps in the procedural ocean pipeline:

1. **Tab ID vs. UI label mismatch.** Internal code still referred to the **Basemap** tab as `"map"` (`MAP_TAB`) and the 2D overview **Map** tab as `"overview"`, requiring a workaround mapping table (`FOSS_EARTH_TAB_LABELS`) and a warning note in `agent-start.md`.
2. **Orbital coastline pop and tight buffer ceiling.** Above `600 km` ASL the coastline store dropped from streamed `z = 6` MVT to bundled `z = 2` polygons, causing smaller islands in archipelagos like Hawaii (Maui, Oahu, Kauai) to vanish while only the Big Island remained (`849 km` ASL vs. `512 km` ASL). In addition, `map.ocean.coastBufferMeters` capped at `10 km` with a `0 m` default; wider coastal transitions need `10 km` default and up to `100 km` max.
3. **Hard shoreline transition and zero-elevation fetch cutoff.** OpenFreeMap MVT tiles bundle roads, buildings, POIs, and labels (30–50× larger than coastline geometry alone), and switching basemap tiles purely at `0 m` ASL ignores shallow underwater shelves (reefs, lagoons, Bahamian banks) while leaving a visible transition where map imagery ends.

## Phase A — Direct tab IDs, wider buffer, and zero orbital pop

1. **Direct tab IDs matching visible labels:**
   - Renamed the Basemap tab ID from `"map"` to `"basemap"` (`BASEMAP_TAB = "basemap"`, rendered as **Basemap**).
   - Renamed the 2D overview map tab ID from `"overview"` to `"map"` (`MAP_TAB = "map"`, rendered as **Map**).
   - Updated all references across `foss-earth/engine`, `foss-earth/app`, `0sfs/fly`, and `UMN-VR/app`, and removed `FOSS_EARTH_TAB_LABELS` and the mismatch table in `docs/docs/agent-start.md`.
2. **Coastline buffer defaults and SDF reach:**
   - Updated `map.ocean.coastBufferMeters` to `default: 10_000` (`10 km`), `bounds: { min: 0, max: 100_000 }` (`0–100 km`), `step: 1_000` (`1 km`).
   - Increased `COASTLINE_SDF_MAX_TEXELS` from `32` to `64` (`DETAIL_PADDED_SIZE = 512 + 2 * 64 = 640`), giving `313 km` SDF reach at `z = 6` equator (`156 km` at `60°` lat) and `1,252 km` at `z = 4` equator so a `100 km` buffer never clamps.
3. **Streamed orbital detail tiers (`z ∈ {4, 6, 8, 10, 12}`):**
   - Added `z = 4` to `COASTLINE_DETAIL_TIERS` and raised `DETAIL_STREAM_MAX_ALT_METERS` from `600 km` to `25,000 km` ASL.
   - Keeps `z = 6` active up to `1,500 km` ASL (eliminating the `849 km` Hawaii pop completely) and `z = 4` from `1,500 km` up to full orbital space.
   - Stamps arriving `z = 4` and `z = 6` tiles into the global `512 × 512` SDF (with `globalZ6Stamped` and `globalFodiStamped` guards so coarser arrivals never overwrite finer detail).

## Phase B — `foss-earth/ocean-data`, free bathymetry, Beer–Lambert water haze, and `-100 m` fetch cutoff

### 1. Why external free bathymetry instead of Google 3D Tiles seabed

Inspection of Google Photorealistic 3D Tiles shows that while open-ocean Google tiles include coarse GEBCO bathymetry in WGS84 ellipsoidal heights (offset ±30–100 m from MSL geoid), metropolitan coastal photogrammetry bakes flat static water near sea level with no water mask or underwater depth. Streaming public-domain bathymetry alongside stripped OSM coastlines works identically across **every** basemap provider (Google 3D Tiles, USGS, OSM, CARTO, etc.).

Free global public-domain bathymetry sources:
- **ETOPO 2022 (NOAA):** 15 arc-second (~450 m), EGM2008 MSL datum, CC0 1.0 Public Domain, bare-earth land + coastal + ocean bathymetry.
- **GEBCO 2025/2026 (Seabed 2030):** 15 arc-second (~460 m), MSL datum, Public Domain (attribution required), global Cloud Optimized GeoTIFFs.

### 2. Static GitHub Pages dataset (`foss-earth/ocean-data`)

All ocean geometry is served as immutable, pre-compressed static binary files on GitHub Pages (`oceanDataBaseUrl`; OpenFreeMap MVT remains the automatic fallback when unset or unreachable).

```
dist/
├── index.bin                          # FODI global z = 8 2-bit quadtree index (16,396 B raw / ~5 KB gz)
├── coast/z{4,6,8,10,12}/{sx}/{sy}.fodc # FODC 4x4 delta-varint coastline supertiles (~0.4-25 KB gz)
└── bathy/z{4,6,8}/{sx}/{sy}.fodb       # FODB 4x4 quantized uint8 bathymetry supertiles (~1-35 KB gz)
```

#### `FODI` — Global Quadtree Ocean Index (`index.bin`)

| Offset | Type | Field |
| --- | --- | --- |
| `0..3` | ASCII | Magic `"FODI"` |
| `4` | `u8` | Format version (`1`) |
| `5` | `u8` | Quadtree zoom `z` (default `8`, `256 × 256` cells) |
| `6` | `u8` | Maximum hosted coastline zoom `maxCoastZoom` (`0` = uncapped/legacy) |
| `7` | `u8` | Maximum hosted bathymetry zoom `maxBathyZoom` (`0` = uncapped/legacy) |
| `8..11` | `u32 LE` | Payload byte length `(4^z) / 4` (`16,384` bytes at `z = 8`) |
| `12..` | `u8[]` | 2-bit cell flags packed LSB-first (`4` cells/byte) |

Cell flag values:
- `0` (`DEEP_OCEAN`): open ocean strictly deeper than `-500 m` ASL (skip coastline & bathymetry fetches — 0 HTTP requests, 0 404s).
- `1` (`INLAND`): strictly land (skip coastline & bathymetry fetches).
- `2` (`COASTAL`): intersects vector shoreline (fetch `FODC` + `FODB`).
- `3` (`SHALLOW_OPEN_OCEAN`): open ocean containing seabed shallower than `-500 m` ASL (fetch `FODB` for shallow shelf water haze & depth-cutoff decisions across the full `0–500 m` fetch depth range).

Clients clamp requested `FODC` and `FODB` tiers to `maxCoastZoom` / `maxBathyZoom` (when non-zero), preventing 404 storms against partial-tier deployments, and apply a 10-minute retry backoff to HTTP `404` responses. Only strictly homogeneous pure-inland or pure-ocean/abyssal supertiles are synthesized from `FODI`; mixed `INLAND + OCEAN` supertiles always fetch via HTTP.

#### `FODC` — `4 × 4` Coastline Supertile (`coast/z{z}/{sx}/{sy}.fodc`)

| Offset | Type | Field |
| --- | --- | --- |
| `0..3` | ASCII | Magic `"FODC"` |
| `4` | `u8` | Format version (`1`) |
| `5` | `u8` | Tile zoom `z` |
| `6` | `u8` | Supertile span `S` (`4`, covering `[sx*4 .. sx*4+3] × [sy*4 .. sy*4+3]`) |
| `7` | `u8` | Flags (`0`) |
| `8..9` | `u16 LE` | Coordinate extent per tile (default `4096`) |
| `10..11` | `u16 LE` | Supertile column `sx = x >> 2` |
| `12..13` | `u16 LE` | Supertile row `sy = y >> 2` |
| `14..15` | `u16 LE` | Reserved (`0`) |
| `16..` | stream | `S × S` row-major tile entries |

Each tile entry begins with 1 byte `kind`:
- `0` = pure land (0 extra bytes)
- `1` = pure ocean (0 extra bytes)
- `2` = coastal: `uvarint ringCount`, then `ringCount` rings, each `uvarint vertexCount` followed by `vertexCount` zigzag-varint `(dx, dy)` delta pairs from `(0, 0)`.

One HTTP GET fills up to 16 tiles (interior `4 × 4` slots prioritized first, followed by the 1-tile EDT halo ring), reducing request count by up to 4–16× and payload size by 30–50× compared to OpenFreeMap MVT.

#### `FODB` — `4 × 4` Bathymetry Supertile (`bathy/z{z}/{sx}/{sy}.fodb`)

| Offset | Type | Field |
| --- | --- | --- |
| `0..3` | ASCII | Magic `"FODB"` |
| `4` | `u8` | Format version (`1`) |
| `5` | `u8` | Tile zoom `z` (`4`, `6`, or `8`) |
| `6` | `u8` | Supertile span `S` (`4`) |
| `7` | `u8` | Samples per tile axis `G` (`64`, so `256 × 256` per supertile) |
| `8..9` | `u16 LE` | Supertile column `sx` |
| `10..11` | `u16 LE` | Supertile row `sy` |
| `12..15` | `u32 LE` | Reserved (`0`) |
| `16..` | stream | `S × S` row-major tile entries |

Each tile entry begins with 1 byte `mode`:
- `0` = uniform tile: 1 byte `code` (all `G × G` samples share `code`).
- `1` = raw grid: `G × G` bytes of non-linear quantized `Uint8` ocean depth.

Non-linear perceptual `Uint8` depth curve (`depthMeters = max(0, -elevationMeters)`):
- `0`: land / shoreline (`0 m`)
- `1..180`: `0.5 m` precision (`0.5 m .. 90.0 m`)
- `181..240`: `5.0 m` precision (`95 m .. 390 m`)
- `241..254`: `200 m` precision (`590 m .. 3,190 m`)
- `255`: deep abyssal (`4,000 m`)

#### GPU `oceanDetailDepth` Premultiplied Validity Packing

The sliding `256 × 256` `detailDepthTexture` packs per-texel validity directly into a compact `RG8` (`TEXTUREFORMAT_RG`) upload on WebGPU and WebGL2 (with `RGBA8` fallback on WebGL1, `coastlineTexture.ts`), while global and detail SDF textures upload zero-copy as `R8` (`TEXTUREFORMAT_RED`):
- `R = valid ? depthCode : 0`
- `G = validMask` (`255` = loaded bathymetry slot, `0` = pending/unloaded slot)

Bilinear filtering across a loaded/unloaded slot border recovers the uncontaminated depth code via `R / max(G, 1e-4)` while `bathyAvail = hasBathymetry * detailWeight * G` smoothly fades unloaded slots back to the SDF shelf-depth estimate. On the CPU, `sampleMinDepthMeters` inspects `detailDepthValidGrid` per texel so pending slots never masquerade as `0 m` shallow water.

### 3. Beer–Lambert RGB water haze and `-100 m` min-depth fetch cutoff

Two live controls in **Basemap → Source**:
- `map.ocean.minFetchDepthMeters` (**Ocean fetch depth**): default `100 m`, bounds `0–500 m`, step `10 m`. Fetches map imagery / Google 3D tiles wherever terrain is above `-minFetchDepthMeters` ASL (shallow coastal shelves, reefs, banks) or within `coastBufferMeters` of land; skips deeper open ocean because water haze has already made the seabed opaque.
- `map.ocean.waterClarityMeters` (**Water clarity**): default `40 m`, bounds `0–200 m`, step `5 m`. Controls Beer–Lambert optical absorption length (`0 m` disables water haze for a crisp shoreline/depth cut while still honoring `minFetchDepthMeters`).

In `OceanSurfaceMaterialPlugin` (WGSL and GLSL, `StandardMaterial` linearised with `DISPLAY_GAMMA` and unlit `PBRBaseMaterial`):
- Optical path length:
  $$L = d \cdot \left(1 + \frac{1}{\max(\cos\theta, 0.15)}\right)$$
  where $\theta$ is the view angle from the local ellipsoid normal and $d$ is either the streamed bathymetry depth (decoded continuously from `oceanDetailDepth`) or a smooth continental-shelf depth estimate derived from the coastline SDF when bathymetry is not loaded.
- Wavelength-dependent RGB absorption (red absorbs ~6.5× faster than blue, green ~2.1× faster than blue):
  $$T_{\text{RGB}} = \exp\!\left(-\frac{(3.6,\ 1.15,\ 0.55)}{\max(\text{clarity}, 1.0)} \cdot L\right)$$
- Schlick Fresnel (`F0 = 0.02`) attenuates seabed visibility at grazing horizon angles, and an outer cutoff envelope (`keepEnv = max(1 - bufCut, depthKeep)` with `safeMinDepth = max(minFetchDepth, 1.0)`) guarantees `T_RGB → 0` smoothly before map tiles stop so no rectangular tile seam ever appears.
- By `d = 100 m` at default `clarity = 40 m`, `T_RGB < (0.001, 0.005, 0.07)` — the seabed fades smoothly into the deep procedural ocean color before the `-100 m` fetch cutoff.

### 4. Flat Ocean low-power mode (`map.ocean = "flat"`)

For phones and low-power GPUs, **Basemap → Source → Ocean surface** also provides `flat` (**Flat (low power)**). It preserves the exact same open-ocean tile culling, `coastBufferMeters` safety band, `minFetchDepthMeters` shelf retention, and smooth bathymetry/distance colour blending at `0 m` ASL while activating the `TERRAIN_OCEAN_FLAT` shader path: zero Beer–Lambert `exp()`, zero Schlick Fresnel, zero camera-vector uniforms, zero `StandardMaterial` gamma `pow()` round-trips, and frozen coastal materials remain frozen across camera movement.
