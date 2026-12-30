# XENOFRONT — Outpost Scrap Flats 9-Slice Map Reference (v1, 2026-12-29)

Test set: full minimap = 3x3 grid; one slice image per square; slices stacked
read top-to-bottom as one map. Style anchor: `reference/biomes/01-outpost-scrap-flats.jpg`.
Spec: `BIOME-ENVIRONMENT-REWORK.md` §3.1. Plates are identity/layout reference, not textures.
PS1 pipeline always-on in game; plates are polished finish — build ground-to-fog under PS1.

## Grid
```
r1: [Salvage Field] [Landing]        [Drone Nest]
r2: [Wreck Canyon]  [Spark-Vent Flats][Chest Vault Nook]
r3: [Guardian Approach][Core]        [Elite Arena]
```
Density rises downward: outer (r1 sparse, teaching) -> mid (r2 wreckage maze)
-> core (r3 ship-hull arena ground). Variation is by role, never recolor:
one palette/fog/flora family across all nine.

## Road logic
Main road: landing (r1c2, enters top-center) -> spark-vent crossroads (r2c2)
-> core (r3c2, terminus, no bottom exit). Branches exit left/right edge-centers
to side squares; side columns connect vertically (r1c1-r2c1-r3c1, r1c3-r2c3-r3c3)
forming loops. Road exits are at frame edge-centers so neighboring slices align;
ground and road continue off-frame — no floating slab, no cliff island.
Hazard: spark-vent grates arcing blue-white electricity, scorch rings.
NOT lava, NOT geysers, NOT traffic cones. Vents flank roads, safe lane always exists.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/scrap-flats/<file>
r1c1-salvage-field.jpg, r1c2-landing.jpg, r1c3-drone-nest.jpg,
r2c1-wreck-canyon.jpg, r2c2-spark-vent-flats.jpg, r2c3-chest-vault-nook.jpg,
r3c1-guardian-approach.jpg, r3c2-core.jpg, r3c3-elite-arena.jpg,
contact-sheet-3x3.jpg (montage), manifest.json.

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, flora/structure silhouettes, hazard read, road
entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- 8 of 9 slices are 2048x1152 (16:9, inherited from anchor); r1c1 is 1600x1600.
- Rust/ochre slightly hotter/more saturated than anchor.
- Road exits near edge-centers, not pixel-exact: r1c1 right entry high,
  r1c3 left entry above center, r3c2 top entry left of center + 4 vents (spec 3),
  r3c3 top entry faint. Topology (which edges) is correct in all nine.
- r1c3 drones small/indistinct, 2 unrequested vents; r2c3 chest reads ornate
  fantasy rather than sci-fi vault crate; r3c2 arena ring loosely defined.
