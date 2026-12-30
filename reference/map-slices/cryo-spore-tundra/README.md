# XENOFRONT — Cryo-Spore Tundra 9-Slice Map Reference (v1, 2026-12-29)

Full minimap = 3x3 grid; one slice image per square; slices stacked read
top-to-bottom as one map. Identity: `BIOME-ENVIRONMENT-REWORK.md` §4.10
(locked silhouette, now built full) + §1 identity law + §2 hazard scale law.
Palette: ice pale `#B8D8E8` / spore pink `#E88AB8`, deep blue shadow.
Flora/structure: frozen mushroom caps (pink frosted), ice shard fields/pillars.
Hazard: brittle ice sheets — thin cracked translucent discs, white crack
networks, dark slow water through cracks, raised cracked rims; crack → slow.
Plates are identity/layout reference, not textures.
Style: TRUE PS1 — chunky low-poly flat-shaded, dithered, low-res chunky pixels,
limited palette; NOT painted/polished. Isometric, edge-to-edge ground, no UI/text.

## Grid
```
r1: [Frozen Cap Field]   [Landing]                 [Ice Shard Field]
r2: [Shard Canyon Maze]  [Brittle-Ice Crossroads]  [Frozen Cache Nook]
r3: [Guardian Approach]  [Core]                    [Elite Arena]
```
Density rises downward: r1 sparse teaching ice plain -> r2 shard maze /
crossroads / cache -> r3 giant caps, shard pillars, arena ground.
Variation is by role, never recolor: one palette/fog/flora family across all nine.

## Road logic
Main road: landing (r1c2, enters top-center) -> brittle-ice crossroads (r2c2)
-> core (r3c2, terminus, NO bottom exit). Branches exit left/right edge-centers
to side squares; side columns connect vertically (r1c1-r2c1-r3c1,
r1c3-r2c3-r3c3) forming loops. Road exits at frame edge-centers so neighboring
slices align; ground and road continue off-frame — no floating slab.
Hazards flank roads/chokepoints, never seal them; safe lane always exists;
none at the landing pad.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/cryo-spore-tundra/<file>
- r1c1-frozen-cap-field.jpg
- r1c2-landing.jpg
- r1c3-ice-shard-field.jpg
- r2c1-shard-canyon-maze.jpg
- r2c2-brittle-ice-crossroads.jpg
- r2c3-frozen-cache-nook.jpg
- r3c1-guardian-approach.jpg
- r3c2-core.jpg
- r3c3-elite-arena.jpg
- contact-sheet-3x3.jpg (montage), manifest.json, README.md

Playground pull instruction: build each grid square to match its slice —
palette, cracked-ice ground pattern, frozen-cap/shard silhouettes, brittle-ice
hazard read, road entry/exit edge-centers — as coded procedural meshes under
the always-on PS1 pipeline.

## Verification / drift disclosure
- All 9 slices 1024x1024 JPG (generated 1600x1600, then PS1 pass: downsample
  320x320, 64-color dithered palette, nearest-neighbor upscale) because the
  raw generations read polished/faceted rather than true PS1.
- Road topology correct in all nine; exits near edge-centers, not pixel-exact:
  r1c1 bottom exit left of center, r1c3 bottom / r2c3 top exits right of center
  (they align with each other), r3c1 right / r3c2 left exits low (align),
  r3c3 left entry low. Main road r1c2->r2c2->r3c2 reads continuous in montage.
- r3c2 core cap is pale/white-pink rather than saturated spore pink; pink glow
  under cap carries accent. r2c3 cache crate small but readable sci-fi vault.
- Some brittle sheets (r2c1, r3c1) read darker/more open-water than thin ice;
  crack network + rim still legible.
