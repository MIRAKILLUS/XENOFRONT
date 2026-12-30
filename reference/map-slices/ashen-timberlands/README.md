# XENOFRONT — Ashen Timberlands 9-Slice Map Reference (v1, 2026-12-29)

Test set: full minimap = 3x3 grid; one slice image per square; slices stacked
read top-to-bottom as one map. Style anchor: `r1c2-landing.jpg` (charcoal ash,
pale grey ash road, ember-cracked burnt trees, red-tipped thorn walls).
Plates are identity/layout reference, not textures.
PS1 pipeline always-on in game; plates post-processed to match (see Drift).

## Grid
```
r1: [Ash Field]        [Landing]      [Burnt Grove]
r2: [Thorn Wall Maze]  [Ember Hollow] [Vault Nook]
r3: [Guardian Approach][Core]         [Elite Arena]
```
Density rises downward: outer (r1 sparse ash field/grove, teaching) -> mid
(r2 thorn maze / crossroads / vault nook) -> core (r3 split-trunk gate,
colossal hollow elder tree with ember heart, thorn-ringed elite arena).
Variation is by role, never recolor: one charcoal/ash/ember/thorn palette,
one fog/flora family across all nine.

## Road logic
Main road: landing (r1c2, gate platform, enters top-center) -> ember hollow
crossroads (r2c2, hollow ember stump beside the crossing) -> core (r3c2,
terminus, NO bottom exit; bottom sealed by thorn wall). Branches exit
left/right edge-centers to side squares; side columns connect vertically
(r1c1-r2c1-r3c1, r1c3-r2c3-r3c3) forming loops; r3 runs guardian approach
(split-trunk gate) -> core -> elite arena. Vault nook (r2c3) exits
top+bottom+left only, sci-fi vault crate in a thorn nook on the right.
Road exits are at frame edge-centers so neighboring slices align; ground and
road continue off-frame — no floating slab, no cliff island.
Hazard: black thorn walls with glowing red-orange tips — barrier/hazard
flanking roads, forming the r2c1 maze, the vault nook, and both arena rings.
NOT lava fields, NOT green vegetation. Thorns flank roads, safe lane exists;
ember cracks/stumps are glow accents, not floor hazards.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/ashen-timberlands/<file>
r1c1-ash-field.jpg, r1c2-landing.jpg, r1c3-burnt-grove.jpg,
r2c1-thorn-wall-maze.jpg, r2c2-ember-hollow.jpg, r2c3-vault-nook.jpg,
r3c1-guardian-approach.jpg, r3c2-core.jpg, r3c3-elite-arena.jpg,
contact-sheet-3x3.jpg (montage).

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, flora/structure silhouettes, thorn hazard read, road
entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- PS1 post-process applied uniformly to all 9 finals (2026-12-29): source
  1600x1600 -> downscale 320x320 -> quantize 96 colors, Floyd-Steinberg
  dither -> nearest-neighbor upscale 960x960 JPG. Contact sheet 2880x2880.
  Originals overwritten; fine detail (ember sparks, thorn tips) chunked by
  design. New slices (r2c2-r3c3) generated PS1 low-poly from r1c2 anchor;
  older four were painterlier pre-process — process unifies the finish.
- Road exits near edge-centers, not pixel-exact: r1c1 right entry above
  center + bottom exit left of center (seam jog vs r2c1 top); r1c3 bottom
  exit right of center (seam jog vs r2c3 top); r2c1 right exit below center.
  Topology (which edges) is correct in all nine.
- r2c2 carries a faint second horizontal track across the upper third
  (inherited from anchor cross) in addition to the true center crossroads;
  treat upper track as decoration, not exits. r2c3 thorn nook ring reads
  nearly closed — entry gap faint; build a clear gap. r3c2 arena floor
  reads grey stone rather than ash; elder tree + ember heart exact to spec.
