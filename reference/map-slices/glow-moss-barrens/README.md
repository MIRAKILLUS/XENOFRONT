# XENOFRONT — Glow-Moss Barrens 9-Slice Map Reference (v1, 2026-12-29)

Test set: full minimap = 3x3 grid; one slice image per square; slices stacked
read top-to-bottom as one map. All nine slices 1600x1600. Plates are
identity/layout reference, not textures. TRUE PS1 chunky pixel dither,
isometric, edge-to-edge terrain, no UI/text. PS1 pipeline always-on in game;
build ground-to-fog under PS1.
Palette: indigo basalt ground #232A44, glowing cyan-teal moss, bone-violet
mushroom caps (pale bone stems, cyan gills), teal crystals, violet spore banks.

## Grid
```
r1: [Moss Field]        [Landing]                 [Glow Pools]
r2: [Spore Drift]       [Stalk-Forest Crossroads] [Vault Nook]
r3: [Guardian Approach] [Elder Core]              [Elite Arena]
```
Density rises downward: outer (r1 open moss/pools, teaching) -> mid (r2
stalk-forest maze) -> core (r3 elder mushroom + basalt arena ground, densest
flora). Variation is by role, never recolor: one palette/fog/flora family
across all nine.

## Road logic
Main road: landing (r1c2, enters top-center) -> stalk-forest crossroads
(r2c2) -> elder core (r3c2, terminus, no bottom exit). Branches exit
left/right edge-centers to side squares; side columns connect vertically
(r1c1-r2c1-r3c1, r1c3-r2c3-r3c3) forming loops. Elite arena (r3c3) is a
corner terminus: exits top (to vault nook) and left (to elder core) only;
right/bottom edges closed by dense flora and spore banks. Road exits are at
frame edge-centers so neighboring slices align; ground and road continue
off-frame — no floating slab, no cliff island.
Hazard: violet spore banks — dense round violet puffball clusters shedding
drifting violet spore particles; banks flank roads and seal arena edges,
safe lane always exists. NOT lava, NOT poison-green, NOT spark-vents.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/glow-moss-barrens/<file>
r1c1-moss-field.jpg, r1c2-landing.jpg, r1c3-glow-pools.jpg,
r2c1-spore-drift.jpg, r2c2-stalk-forest-crossroads.jpg, r2c3-vault-nook.jpg,
r3c1-guardian-approach.jpg, r3c2-elder-core.jpg, r3c3-elite-arena.jpg,
contact-sheet-3x3.jpg (montage).

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, flora/structure silhouettes, hazard read, road
entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- Road exits near edge-centers, not pixel-exact (incl. r3c3 left entry above
  center, its basalt ring broken/loose rather than a clean circle).
  Topology (which edges) is correct in all nine.
- r1c2 landing moss denser than spec (reads mid-density, not sparse outer).
- r2c3 vault nook carries an extra spore bank beyond spec.
- r3c2 elder core ring reads tech-like (glowing cyan panels, machined tiers)
  rather than natural basalt; build as natural stone in game.
