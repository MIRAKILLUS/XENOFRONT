# XENOFRONT — Static Storm Dunes 9-Slice Map Reference (v1, 2026-12-29)

Silhouette biome (§4.9 of `BIOME-ENVIRONMENT-REWORK.md`) promoted to full map set.
Full minimap = 3x3 grid; one slice image per square; slices stacked read
top-to-bottom as one map. Plates are identity/layout reference, not textures.
PS1 pipeline always-on in game; build ground-to-fog under PS1.

Identity: sand ochre `#C99A5A` / static white-blue `#D8F0FF`; rippled dune
ridges, glass fulgurite trees (branching translucent pale-blue lightning-fossil
glass), glass shard litter. Hazard: roaming static storms — large dark
grey-blue low-poly cloud cells hovering low, jagged white-blue lightning arcs,
dark scorch ring beneath; they flank roads/chokepoints, safe lane always exists,
never within landing zone. Hazard scale per rework §2 (radius 2.2–3.5u,
coverage outer 2–4% / mid 6–9% / core 10–14%).

Style: TRUE PS1 — chunky low-poly flat-shaded facets, low-res pixelated
textures, dithered limited palette, aliased edges. NOT painted/polished.
Isometric, edge-to-edge ground, no UI/text/characters.

## Grid
```
r1: [Glass Shard Field] [Landing]          [Fulgurite Grove]
r2: [Dune Ridge Maze]   [Storm Crossroads] [Buried Cache Nook]
r3: [Guardian Approach] [Storm Core]       [Elite Storm Arena]
```
Density rises downward: outer (r1 sparse, teaching, 0–1 small storm cell)
-> mid (r2 ridge maze / crossroads / cache hollow, 1–2 cells)
-> core (r3 fulgurite avenue, fused-glass core arena, elite arena, 2 cells each).
Variation is by role, never recolor: one palette/flora/hazard family across all nine.

## Road logic
Main road: landing (r1c2, enters top-center) -> storm crossroads (r2c2,
four-way) -> storm core (r3c2, terminus at fused-glass arena, no bottom exit).
Branches exit left/right edge-centers to side squares; side columns connect
vertically (r1c1-r2c1-r3c1, r1c3-r2c3-r3c3) forming loops. Road exits sit at
frame edge-centers so neighboring slices align; ground and road continue
off-frame — no floating slab, no cliff island.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/static-storm-dunes/<file>
r1c1-glass-shard-field.jpg, r1c2-landing.jpg, r1c3-fulgurite-grove.jpg,
r2c1-dune-ridge-maze.jpg, r2c2-storm-crossroads.jpg, r2c3-buried-cache-nook.jpg,
r3c1-guardian-approach.jpg, r3c2-storm-core.jpg, r3c3-elite-storm-arena.jpg,
contact-sheet-3x3.jpg (montage), manifest.json.

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, fulgurite/ridge silhouettes, storm-cell hazard read,
road entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.
Storm cells roam (drift between anchor points); plates show one frozen position.

## Drift disclosure
- All 9 slices 1600x1600. Generated plates read smoother/more polished than
  true PS1; corrected in post (downsample to 320px, 96-color dithered palette,
  nearest-neighbor upscale) for chunky low-res dither. Sand ripple detail is
  still finer than a native PS1 texture would be.
- Sand runs hotter/more orange than `#C99A5A` in places; fulgurite trees read
  slightly icy/crystalline rather than glassy-translucent.
- Road exits near edge-centers, not pixel-exact: r3 row horizontal road sits
  low in-frame (r3c1 right / r3c2 left+right / r3c3 left all align with each
  other, below center); r3c1 top entry and r3c3 top entry off-center but align
  with the r2 column exits above them. Topology (which edges) is correct in
  all nine; contact sheet reads as one continuous map.
- r2c3 cache crate small/dark, reads more like a wreck hatch than a vault
  crate; r1c2 landing pad dark, beacon small. r3c1 fulgurite avenue very dense.
