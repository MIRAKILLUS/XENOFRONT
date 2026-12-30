# XENOFRONT — Resonance Crystal Chasm 9-Slice Map Reference (v1, 2026-12-29)

Full minimap = 3x3 grid; one slice image per square; slices stacked read
top-to-bottom as one map. Spec: `BIOME-ENVIRONMENT-REWORK.md` §1, §2, §4 item 8
(locked silhouette, now full: Boss 2 Volt-Leviathan). Plates are identity/layout
reference, not textures. Identity: deep violet `#2A1E4A` / crystal cyan `#6FE8FF`;
crystal spire forest, chasm bridges; hazard: resonance shockwaves.
Style: TRUE PS1 low-poly chunky triangles, flat shading, dither, low-res textures
(384px render buffer, 128-color dithered palette, nearest upscale to 1024x1024) —
NOT painted/polished. Isometric consistent, edge-to-edge, no UI/text.

## Grid
```
r1: [Crystal Shard Field] [Landing]            [Resonance Grove]
r2: [Chasm Bridge Maze]   [Resonance Crossroads][Crystal Vault Nook]
r3: [Leviathan Approach]  [Core — Volt-Leviathan][Elite Arena]
```
Density rises downward: r1 sparse teaching shard fields/grove -> r2 chasm
bridges, crossroads, vault nook -> r3 dense spire forest, boss core, elite
arena. Variation is by role, never recolor: one palette/fog/crystal family
across all nine.

## Road logic
Main road/bridge: landing (r1c2, enters top-center) -> resonance crossroads
(r2c2, exits all four edge-centers) -> core (r3c2, boss terminus, NO bottom
exit — solid crystal wall). Branches exit left/right edge-centers to side
squares; side columns connect vertically (r1c1-r2c1-r3c1, r1c3-r2c3-r3c3)
forming loops. Road exits at frame edge-centers so neighboring slices align;
ground and road continue off-frame — no floating slab, no cliff island.
Hazard: resonating crystals emitting resonance shockwaves, read as glowing
cyan ring telegraphs on the ground around each crystal (per §2 scale law:
large footprint, flanking roads/chokepoints, safe lane always exists).
Boss: r3c2 shows the full Volt-Leviathan silhouette coiled in the circular
core arena — dark violet segmented serpentine body, glowing cyan crystal
fins/spines, horned head raised, electric arcs.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/resonance-crystal-chasm/<file>
r1c1-crystal-shard-field.jpg, r1c2-landing.jpg, r1c3-resonance-grove.jpg,
r2c1-chasm-bridge-maze.jpg, r2c2-resonance-crossroads.jpg,
r2c3-crystal-vault-nook.jpg, r3c1-leviathan-approach.jpg, r3c2-core.jpg,
r3c3-elite-arena.jpg, contact-sheet-3x3.jpg (montage), manifest.json, README.md.

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, crystal-spire/bridge silhouettes, hazard ring read,
road entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- All nine slices 1024x1024 square. Road exits near edge-centers, not
  pixel-exact: r1c1 bottom exit left of center; r2c1 right exit above center;
  r3c1 right exit low (bridge meets r3c2 left entry acceptably); r3c2 top
  entry right of center; r3c3 top entry right of center, left entry below
  center. Topology (which edges) is correct in all nine; r3c2 has no bottom
  exit, r3c3 no bottom/right exit (regenerated once to remove a bottom stub).
- Violet runs more saturated/brighter than `#2A1E4A` in lit areas; cyan
  crystals brighter than `#6FE8FF` at highlights. Ground base reads on-spec.
- r1c2 landing pod small/indistinct inside its beacon ring; r3c1 giant
  crystal ribs read partly as pale arcs; r3c2 Volt-Leviathan is a coiled
  top-down silhouette (head/fins readable, body reads spiral from above) —
  full creature inside frame as specified, not a side-profile plate.
- PS1 finish enforced in post (low-res buffer + dithered palette); source
  generations were cleaner low-poly than a native PS1 frame.
