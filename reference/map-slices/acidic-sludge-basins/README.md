# XENOFRONT — Acidic Sludge Basins 9-Slice Map Reference (v1, 2026-12-29)

Test set: full minimap = 3x3 grid; one slice image per square; slices stacked
read top-to-bottom as one map. Style anchor: `reference/biomes/05-acidic-sludge-basins.jpg`.
Spec: `BIOME-ENVIRONMENT-REWORK.md` §3.5. Plates are identity/layout reference, not textures.
TRUE PS1 finish: chunky low-poly forms, flat shading, ordered dither, 15-bit color,
low-res nearest-neighbor pixelation (256px source upscaled to 1024). PS1 pipeline
always-on in game; build ground-to-fog under PS1.

## Grid
```
r1: [Crystal Field]    [Landing]          [Pod Nursery]
r2: [Basin Steps]      [Sludge Crossroads][Skull Vault Nook]
r3: [Guardian Approach][Ribcage Core]     [Elite Arena]
```
Density rises downward: outer (r1 crust flats, crystal fields, teaching pool)
-> mid (r2 basin steps, pod batteries) -> core (r3 god-corpse ribcage basin,
sludge lake segments, pod ring). Variation is by role, never recolor:
one palette/fog/flora family across all nine — sulfur crust `#C9B96A`,
sludge bile `#7FA02E`, bone `#E3DCC8`, crystal sulfur `#F2D13C`,
fog yellow-green `#6A6A3A`. Flora: sulfur crystal spires, mortar-pod plants,
bile reeds. Structures: bone ribcage arches, skull boulders.
Landmark: god-corpse ribcage spanning the core basin (r3c2).

## Road logic
Main road: landing (r1c2, enters top-center) -> sludge crossroads (r2c2)
-> ribcage core (r3c2, terminus, no bottom exit). Branches exit left/right
edge-centers to side squares; side columns connect vertically (r1c1-r2c1-r3c1,
r1c3-r2c3-r3c3) forming loops. Road exits are at frame edge-centers so
neighboring slices align; ground and road continue off-frame — no floating
slab, no cliff island.
Hazard: large dimensional sludge pools (raised blistered rims, slow + damage
tick per §3.5) + destructible mortar-pod plants lobbing bile globs.
Pools flank roads, safe lane always exists, never sealing a road.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/acidic-sludge-basins/<file>
r1c1-crystal-field.jpg, r1c2-landing.jpg, r1c3-pod-nursery.jpg,
r2c1-basin-steps.jpg, r2c2-sludge-crossroads.jpg, r2c3-skull-vault-nook.jpg,
r3c1-guardian-approach.jpg, r3c2-ribcage-core.jpg, r3c3-elite-arena.jpg,
contact-sheet-3x3.jpg (montage), manifest.json.
All slices 1024x1024; contact sheet 1536x1536.

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, flora/structure silhouettes, hazard read, road
entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- Road exits near edge-centers, not pixel-exact: r1c1 right entry high,
  r1c2 branch roads diagonal (exit left-upper / right-lower, topology correct),
  r1c3 bottom exit right of center, r3c2 left/right exits faint under sludge.
  Topology (which edges) is correct in all nine; r3c2 has no bottom exit.
- r2c2 has four corner pools (spec'd two) — coverage reads core-heavy for mid.
- r3c1 road reads as cracked stone slab causeway rather than worn dirt.
- Mortar pods carry teal glow spots inherited from anchor (not in §3.5 palette);
  sludge reads brighter yellow-green than bile `#7FA02E` in r2–r3.
- PS1 pixelation/dither applied in post over generated low-poly renders;
  underlying geometry is chunkier than anchor but smoother than true PS1 meshes.
