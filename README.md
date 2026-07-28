# Geometric Fade Generator

A single-file HTML tool for turning a DXF panel outline into a perforated pattern with fade-based density control. Load a panel exported from Fusion 360 (or any CAD tool), pick a cell shape (hex, triangle, square, diamond, circle, slot, Voronoi), and tune fade layers that shrink or drop perforations as they approach the panel edge, an exclusion feature, or the panel center.

Runs entirely in the browser — no server, no build step, no install.

## Features

- **Cell shapes**: hexagon, triangle, square, diamond, circle, slot, Voronoi (organic irregular cells).
- **Fade layers** in a dedicated section:
  - Slot width taper (slot mode)
  - Edge fade — feathering + multiplier
  - Panel-feature (exclusion) fade — feathering + multiplier
  - Radial fade — inner/outer radius + multiplier
- **DXF import** with unit auto-detection and construction-line filtering.
- **Multi-segment slot clipping** — slots that cross an exclusion appear as separate pieces on each side.
- **Patterns**: save, load, duplicate, rename, delete settings snapshots. Persisted per-browser via `localStorage`.
- **Hover-preview** on saved patterns.
- **Undo / redo** (`⌘Z` / `⌘⇧Z`) for both input tweaks and preset actions.
- **Compact-mode toggle** to hide the sidebar and fill the screen with the preview.
- **DXF and SVG export** ready for CAD import (Fusion 360 tested).

## Running it

Just open `geometric-fade-generator.html` in any modern browser. Or serve the folder over any static HTTP server, e.g.:

```
python3 -m http.server 8765
open http://localhost:8765/geometric-fade-generator.html
```

## Dependencies

The tool loads two libraries from a public CDN at runtime. Both are MIT-licensed; credit and thanks go to their authors.

| Library | Purpose | License |
|---|---|---|
| [dxf-parser](https://github.com/gdsestimating/dxf-parser) v1.1.2 | Parsing input DXF files (LWPOLYLINE, POLYLINE, LINE, ARC, CIRCLE, with OCS + bulge support) | MIT |
| [@turf/turf](https://turfjs.org/) v6.5.0 | Polygon operations: Voronoi tessellation, centroids, buffers, intersections, point-in-polygon | MIT |

No other dependencies. All CAD/DXF file generation, fade math, geometry sampling (Poisson-disc), and UI is original code in `geometric-fade-generator.html`.

## Project structure

Everything lives in `geometric-fade-generator.html` — CSS, JavaScript, HTML, all in one file. The `test_*.dxf` files are sample panels for testing.
