# XENOFRONT — Sporewood Wetlands 9-Slice Map Reference (v1, 2026-12-29)

Boss 1 biome (Chitin Matriarch, T2). Full minimap = 3x3 grid; one slice image
per square; slices stacked read top-to-bottom as one map. Style anchor:
`reference/biomes/04-sporewood-wetlands.jpg`. Spec:
`BIOME-ENVIRONMENT-REWORK.md` §3.4 (identity law §1, hazard scale law §2).
Plates are identity/layout reference, not textures. PS1 pipeline always-on in
game; slices are finished to a PS1 read (320px nearest-neighbor pixel grid +
dither) — build ground-to-fog under PS1.

## Grid
```
r1: [Shallow Channels]   [Landing]             [Spore-Cap Grove]
r2: [Curtain Forest]     [Acid-Pool Crossroads][Sunken Cache Nook]
r3: [Matriarch Approach] [Hive-Mound Core]     [Elite Brood Arena]
```
Density rises downward: outer (r1 shallow channels, small caps, teaching pool)
-> mid (r2 curtain forest, pool chains) -> core (r3 hive-mound arena, acid
moat segments, egg sacs/chitin spines). Variation is by role, never recolor:
one palette/fog/flora family across all nine — mud `#33263A`, violet water
`#6A4FA0`, caps `#A04FD8`, acid chartreuse `#B8E02E`, fog violet `#3E2A55`.

## Road logic
Main road: landing (r1c2, enters top-center) -> acid-pool crossroads (r2c2)
-> hive-mound core (r3c2, boss arena terminus, no bottom exit). Branches exit
left/right edge-centers to side squares; side columns connect vertically
(r1c1-r2c1-r3c1, r1c3-r2c3-r3c3) forming loops. Road exits are at frame
edge-centers so neighboring slices align; ground and road continue off-frame
— no floating slab, no cliff island.
Hazard: large bubbling chartreuse acid pools, raised blistered rims, bubble
domes, gas wisps (radius 2.5–3.5u per spec; damage + armor shred −15% 3s
rider). Pools flank roads/channels and pinch routing; a safe dry lane always
exists. NOT flat circles. Water channels slow 15% (terrain, not hazard).

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/sporewood-wetlands/<file>
r1c1-shallow-channels.jpg, r1c2-landing.jpg, r1c3-spore-cap-grove.jpg,
r2c1-curtain-forest.jpg, r2c2-acid-pool-crossroads.jpg, r2c3-sunken-cache-nook.jpg,
r3c1-matriarch-approach.jpg, r3c2-hive-mound-core.jpg, r3c3-elite-brood-arena.jpg,
contact-sheet-3x3.jpg (montage), manifest.json.
All slices 1024x1024; contact sheet 1536x1536.

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern (mud banks, carved violet channels, root ridges),
flora/structure silhouettes (giant caps + spore curtains, glowing fungi, root
arches, chitin shards, hive-mound landmark), hazard read (dimensional acid
pools flanking roads, safe lane), road entry/exit edge-centers — as coded
procedural meshes under PS1 pipeline.

## Drift disclosure
- Roads are muddy root-and-stone trails and read fainter than ideal; exits sit
  near edge-centers, not pixel-exact: r1c2 bottom exit left of center with
  faint left/right arms, r2c2 horizontal crossroad arm faint (vertical spine
  clear), r3c2 left/right exits faint. Topology (which edges) is correct in
  all nine; r3c2 has no bottom exit. A bolder-road regeneration pass was
  rejected: camera flattened to top-down and the hive-mound read cute.
- PS1 finish is a 320px downscale + 128-color dither + nearest upscale over
  generated geometry; underlying prop detail is denser/more faceted than a
  native low-poly render. Chunky pixel/dither read is consistent across nine.
- Magenta caps slightly more saturated than anchor/spec hexes.
- r1c2 corner acid pool larger than a teaching instance and hive-mound
  silhouette at the bottom edge is small; r2c3 cache crate is small and sits
  at the right edge rather than center of its nook; r3c3 arena ring is
  chitin/egg-sac defined but loosely circular.
