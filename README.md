# Mohenjo-daro & the Indus — 3D

An interactive, single-file WebGL model of the Bronze Age city of **Mohenjo-daro** (Larkana District, Sindh, Pakistan) and its surrounding **Indus floodplain**, with a satellite-imagery drape on the terrain.

No build step, no bundler, no backend: one `index.html` plus [three.js r128](https://threejs.org/) from a CDN.

```
27.33°N 68.14°E  ·  9 km × 6 km terrain  ·  origin = site centre
```

## Quick start

```bash
# any static server works; opening index.html directly also works
python3 -m http.server 8000
# → http://localhost:8000
```

Requires a WebGL-capable browser (Chrome, Edge, Firefox, Safari) and internet access on first load for the three.js CDN script. To run fully offline, download `three.min.js` (r128), place it next to `index.html`, and change the `<script src>` tag.

## Features

- **Procedural terrain** (480 × 320 grid) built from an analytic height function `H(x, z)`: meandering Indus channel, levees, sand bars, floodplain trough, the Pleistocene ridge the city sits on, the citadel mound (~11 m) and the Lower Town platform.
- **Schematic city reconstruction**, instanced for performance (a single `InstancedMesh` for all boxes, one for trees):
  - Lower Town orthogonal street grid with recursively subdivided plots and courtyard houses
  - Citadel with perimeter wall and towers, Great Bath, Granary (3 × 9 block grid), assembly hall with pillars, "College of Priests", and the later Kushan-era stupa
  - Modern hamlets and riverside / field-edge trees
- **Satellite drape** on the terrain, with a built-in procedural stand-in (see below) or your own imagery.
- **Flood slider** (−3 m to +9 m): watch the Indus spill over the floodplain and the citadel become an island.
- Vertical exaggeration, sun azimuth/elevation with 4096² PCF soft shadows, five camera presets with eased transitions, HTML labels, compass.
- Touch support: one-finger orbit, two-finger pan + pinch zoom.

## Controls

| Input | Action |
|---|---|
| Left-drag | Orbit |
| Right-drag / Shift-drag / middle-drag | Pan |
| Wheel / pinch | Zoom |
| Panel buttons | Camera presets (Overview, Site, Citadel, River, Top-down) |

## Satellite imagery: read this

The page **cannot fetch real imagery at runtime**. Hosted-page CSPs block remote images and cross-origin `fetch`, and tile servers generally require attribution and have their own terms. So the default drape is a **procedurally generated stand-in** (2048 × 1366 canvas texture: water, sand bars, field patchwork, desert scrub, roads, canals, tree dots, and the model's own building footprints). Its fields and roads are invented, not observed.

To drape real imagery:

1. Capture a **north-up** satellite image at **3:2 aspect** covering exactly these bounds (WGS84):

   | | |
   |---|---|
   | West | `68.1035° E` |
   | East | `68.1945° E` |
   | North | `27.3563° N` |
   | South | `27.3021° N` |

2. In the side panel open **Use real satellite imagery → Load image…**.
3. Fine-tune with the east–west / north–south shift and zoom sliders until the river and site outline line up.
4. Disable **Modelled Indus water** (done automatically on load) since the real image already shows the river.

Please respect the imagery provider's licence and attribution requirements for whatever source you use.

## How it works

- **Coordinates:** metres, `x` east, `z` south, `y` up. Terrain spans `x ∈ [−3500, 5500]`, `z ∈ [−3000, 3000]`.
- **Vertical exaggeration** is applied as `world.scale.y`, so terrain, buildings, trees and water scale together.
- **Texture mapping:** the texture's top row is north. Canvas pixel `(px, py)` ↔ world `x = −3500 + px/2048·9000`, `z = −3000 + py/1366·6000`.
- **Texture generation** runs in chunks (`setTimeout`) so the UI stays responsive: a 1024 × 683 height grid is sampled from `H`, then a per-pixel pass classifies water / shore / bars / fields / scrub / site ground; footprints, roads, canals and trees are painted on top via 2D canvas.
- **Determinism:** layout uses a seeded PRNG (mulberry32), so the city and tree placement are identical on every load.
- **Water:** a translucent Phong plane whose height is the flood-level slider.
- **Custom orbit controls** (~40 lines) instead of `OrbitControls`, to keep the file self-contained.

## Accuracy and limitations

- Building layout is **schematic**: an artist's reconstruction of the grid, mounds and major monuments, not survey data. Positions and sizes of named structures are approximate.
- Terrain relief is **synthetic**; no DEM (SRTM, Copernicus, etc.) is used. Real floodplain relief is far subtler than the exaggerated mounds and channel here.
- The Indus position (~2.8 km east of the site centre) and its meanders are approximate, based on the commonly cited ~3 km distance from the ruins.
- Present-day river course differs from the Bronze Age one; this model shows the modern setting.
- Performance: roughly 5–7k instanced boxes plus ~1.7k trees. Fine on modern GPUs; lower the shadow map size in the source (`sun.shadow.mapSize`) for weak mobile devices.

## Ideas for extension

- Replace `H(x, z)` with a real DEM heightmap (Copernicus GLO-30 or SRTM), sampled into the terrain geometry
- Tile real imagery at multiple zoom levels for higher resolution near the site
- Add excavation-area overlays (HR, VS, DK-G) from published plans
- Export to glTF for use in Blender / Unity

## Tech

HTML5 · JavaScript (ES2015+, no dependencies beyond three.js r128) · WebGL via three.js · Canvas 2D

## Licence

Add your preferred licence here (e.g. MIT). three.js is MIT-licensed.
