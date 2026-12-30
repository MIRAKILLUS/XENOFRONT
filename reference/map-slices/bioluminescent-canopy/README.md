# XENOFRONT — Bioluminescent Canopy 9-Slice Map Reference (v1, 2026-12-29)

Status: **silhouette biome** (`BIOME-ENVIRONMENT-REWORK.md` §4.7 — identity only,
no build in contest scope), now given a full 9-slice map reference; **may ship
if time** allows after the six contest biomes. Identity: emerald `#1E6A4A` /
glow gold `#FFD24F`; giant leaf platforms, vine bridges; hazard falling
seed-pods (telegraphed drops, impact rings).
Full minimap = 3x3 grid; one slice image per square; slices stacked
read top-to-bottom as one map. Plates are identity/layout reference, not textures.
Style: TRUE PS1 low-poly render — chunky triangles, flat shading, dither,
low-res nearest-neighbor textures (256px framebuffer finish, 64-color palette
quantize, nearest upscale to 1024). NOT painted facets, NOT polished diorama.
Consistent isometric camera; terrain edge-to-edge, no slab island; no UI/text.

## Grid
```
r1: [Seedling Nursery] [Landing]          [Pollen Drift]
r2: [Vine-Bridge Maze] [Canopy Crossroads][Seed-Pod Cache Nook]
r3: [Guardian Bough]   [Heartwood Core]   [Elite Crown Arena]
```
Density rises downward: outer (r1 sparse, teaching — seedlings, pollen,
1 teaching seed-pod ring per side square) -> mid (r2 vine-bridge maze,
crossroads, cache nook) -> core (r3 guardian tree, heartwood arena,
elite crown arena, densest pod drops). Variation is by role, never recolor:
one palette/fog/flora family across all nine — giant leaf platforms,
curled fern fronds, glow-stalk plants, hanging seed pods, gold pollen motes.

## Road logic
Main road: landing (r1c2, enters top-center, giant leaf platform + drop-pod)
-> canopy crossroads (r2c2) -> heartwood core (r3c2, terminus, NO bottom
exit, bottom sealed by roots/giant leaves). Branches exit left/right
edge-centers to side squares; side columns connect vertically
(r1c1-r2c1-r3c1, r1c3-r2c3-r3c3) forming loops. Road exits are at frame
edge-centers so neighboring slices align; ground and road continue off-frame —
no floating slab, no cliff island.
Hazard: falling seed-pods — pod mid-air above a glowing gold telegraph
impact ring with dark shadow circle; ring count/size rises downward
(r1 teaching singles -> r2 pairs flanking roads -> r3 large concentric
rings, 3+ per square). Pods flank roads, safe lane always exists (§2 law:
telegraph before impact, never sealing a road).

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/bioluminescent-canopy/<file>
r1c1-seedling-nursery.jpg, r1c2-landing.jpg, r1c3-pollen-drift.jpg,
r2c1-vine-bridge-maze.jpg, r2c2-canopy-crossroads.jpg, r2c3-seed-pod-cache-nook.jpg,
r3c1-guardian-bough.jpg, r3c2-heartwood-core.jpg, r3c3-elite-crown-arena.jpg,
contact-sheet-3x3.jpg (montage), manifest.json.
All slices 1024x1024 square. Source row strips kept in `rows/` (3072x1024,
one contiguous strip per grid row, sliced into thirds).

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, flora/structure silhouettes, hazard read, road
entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.
Silhouette biome: build only if time remains after contest biomes; identity
locks (§4.7) govern, plates show the full-map layout if unlocked.

## Drift disclosure
- Generated as 3 contiguous row strips and sliced into thirds, so horizontal
  roads align perfectly within each row and the center column (main road
  r1c2->r2c2->r3c2) aligns top-to-bottom; side-column vertical exits are
  present in every square (topology correct) but off edge-center at the
  seams: r1c1 bottom exit right of center vs r2c1 top entry faint/absent,
  r1c3 bottom exit left of center vs r2c3 top entry faint, r2c1 bottom exit
  left of center vs r3c1 top entry right of center, r2c3 bottom exit right
  of center vs r3c3 top entry near left edge. Build exits at true
  edge-centers; do not copy seam positions.
- Base renders leaned polished/painterly; corrected with PS1 finish pass
  (256px downscale, 64-color dithered quantize, nearest upscale) — chunky
  pixels/dither now read true PS1, but underlying geometry silhouettes are
  softer than hand-modeled low-poly. Emerald reads slightly teal vs #1E6A4A.
- r3 impact rings render as large concentric gold circles (more magic-ring
  than scorch/telegraph); in build, keep one telegraph ring + shadow per pod.
- r2 dark canopy-void gaps between leaves read near-black; r2c3 chest reads
  ornate fantasy rather than sci-fi vault crate; r1c2 drop-pod small.
- No UI/text in any slice; terrain edge-to-edge in all nine, no slab island.
