# XENOFRONT — Obsidian Rift Wastes 9-Slice Map Reference (v1, 2026-12-29)

Full minimap = 3x3 grid; one slice image per square; slices stacked read
top-to-bottom as one map. Spec: `BIOME-ENVIRONMENT-REWORK.md` §1, §2, §4
(silhouette 11, now full). Plates are identity/layout reference, not textures.
Style: TRUE PS1 — chunky low-poly, flat-shaded facets, dithered low-res
textures, limited palette. NOT painted/polished. Isometric, edge-to-edge,
no UI/text/characters. PS1 pipeline always-on in game.

## Identity
Obsidian black `#14121A` cracked glass-plate ground, magma `#FF5A2A` glow in
cracks, black glass shard fields (tall low-poly blades), violet-black fog
tint, ember particles. Pale ash-grey road for routing read.
Hazard: magma fissure eruptions — cracked ground fissure + raised rim debris
+ erupting particle column (chunky spark pixels, stacked translucent layers).
NOT traffic cones, NOT single smooth cones, NOT flat circles. Fissures flank
roads/chokepoints, safe lane always exists (§2 scale law).

## Grid
```
r1: [Glass Shard Field] [Landing]          [Rift Overlook]
r2: [Shard Maze Canyon] [Magma Crossroads] [Obsidian Vault Nook]
r3: [Guardian Approach] [Rift Core]        [Elite Arena]
```
Density rises downward: outer (r1 sparse, teaching) -> mid (r2 shard maze,
crossroads, vault) -> core (r3 gate, core crater, arena ring). Variation is
by role, never recolor: one palette/fog/shard family across all nine.

## Road logic
Main road: landing (r1c2, enters top-center) -> magma crossroads (r2c2)
-> rift core (r3c2, terminus, no bottom exit). Branches exit left/right
edge-centers to side squares; side columns connect vertically
(r1c1-r2c1-r3c1, r1c3-r2c3-r3c3) forming loops. Road exits at frame
edge-centers so neighboring slices align; ground and road continue
off-frame — no floating slab, no cliff island.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/obsidian-rift-wastes/<file>
r1c1-glass-shard-field.jpg, r1c2-landing.jpg, r1c3-rift-overlook.jpg,
r2c1-shard-maze-canyon.jpg, r2c2-magma-crossroads.jpg,
r2c3-obsidian-vault-nook.jpg, r3c1-guardian-approach.jpg, r3c2-rift-core.jpg,
r3c3-elite-arena.jpg, contact-sheet-3x3.jpg (montage), manifest.json.
All slices 1600x1600.

Playground pull instruction: build each grid square to match its slice —
palette, ground pattern, shard/structure silhouettes, hazard read, road
entry/exit edge-centers — as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- Verified on contact sheet; r1c1, r1c3, r3c3 regenerated once (road exits
  sat high of edge-center; arena ring did not read). Final set accepted.
- Road exits near edge-centers, not pixel-exact: r1c1 bottom exit
  left-of-center, r1c3 bottom exit right-of-center, r2c1 top/bottom exits
  left-of-center, r2c3 top/bottom exits right-of-center, r3c1 top exit
  left-of-center and right exit low (aligns with r3c2 left entry, also low),
  r3c3 top exit right-of-center. Topology (which edges) correct in all nine;
  r3c2 has no bottom exit, terminus holds.
- r3c1 guardian gate reads as two leaning monoliths flanking the road bend,
  not a full arch over it. r3c2 core is a fissure crater eruption rather
  than a raised core structure; ring of monoliths partial.
- Eruption columns show stacked-layer structure (§2) but read slightly
  tornado-like in r1c1/r2c3; fissure base + pixel sparks keep the read.
  Never traffic-cone shaped.
- Ground crack glow slightly painterly in places vs strict PS1 dither;
  shard geometry, facets, and spark pixels carry the PS1 read.
