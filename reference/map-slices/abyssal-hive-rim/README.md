# XENOFRONT — Abyssal Hive Rim 9-Slice Map Reference (v1, 2026-12-29)

Test set: full minimap = 3x3 grid; one slice image per square; slices stacked
read top-to-bottom as one map. Style anchor: r1c2-landing (this set).
Palette: indigo #1A1430 ground, amber #FFB02E eggs/acid, black chitin,
pale bone road. Plates are identity/layout reference, not textures.
PS1 pipeline always-on in game; build ground-to-fog under PS1.

## Grid
```
r1: [Egg Field]        [Landing]              [Membrane Bridgehead]
r2: [Chitin Gallery Maze][Acid Tide Crossroads][Digestive Vault Nook]
r3: [Guardian Approach][Final Core]           [Elite Brood Arena]
```
Density rises downward: outer (r1 egg fields, landing) -> mid (r2 chitin
maze, acid crossroads, vault nook) -> core (r3 guardian corridor, Hive
Overmind arena terminus, elite brood arena). One palette/flora family
across all nine; variation is by role, never recolor.

## Road logic
Main road: landing (r1c2, enters top-center) -> acid tide crossroads
(r2c2, four exits) -> final core (r3c2, terminus, NO bottom exit).
Branches: r2c2 left/right to chitin gallery maze (r2c1) and digestive
vault nook (r2c3, exits top/bottom/left, sci-fi vault in right nook);
r3c1 guardian approach exits top/right; r3c3 elite brood arena exits
top/left; r3c2 exits top/left/right. Side columns connect vertically
forming loops. Road exits are at frame edge-centers so neighboring
slices align; ground and road continue off-frame — no floating slab,
no cliff island. Hazard: amber acid channels/pools flanking roads,
safe lane always exists. NOT lava.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/abyssal-hive-rim/<file>
r1c1-egg-field.jpg, r1c2-landing.jpg, r1c3-membrane-bridgehead.jpg,
r2c1-chitin-gallery-maze.jpg, r2c2-acid-tide-crossroads.jpg,
r2c3-digestive-vault-nook.jpg, r3c1-guardian-approach.jpg,
r3c2-final-core.jpg, r3c3-elite-brood-arena.jpg,
contact-sheet-3x3.jpg (montage).

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, chitin/egg silhouettes, acid hazard read, road
entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- All nine slices 1600x1600 square; contact sheet 2400x2400.
- Finish is slightly painterly/detailed with visible chunky pixelation,
  not true flat PS1 dither; indigo renders more saturated violet than
  #1A1430; amber eggs read faceted/crystalline.
- Road exits near edge-centers, not pixel-exact (e.g. r2c2 left/right
  slightly above center, r3c1 right slightly below center).
- Earlier slices: r1c1 amber pool oversized (dominates top-left);
  r1c2 left/right branch stubs disconnected from the central road.
- r3c2: Hive Overmind silhouette and sealed bottom (no exit) are correct,
  but the top road is blocked by the Overmind mass and the left/right
  road stubs are disconnected from the arena — topology intent is
  top/left/right, visual connection is broken; regenerate or treat as
  silhouette reference only.
- r2c3 vault reads clearly sci-fi (angular metal, amber seams), good.
  r2c2 acid channels flank all four road arms, safe lane clear, good.
