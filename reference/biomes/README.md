# XENOFRONT — Biome Environment References v1 (2026-12-29)

One isometric environment plate per contest biome. Identity reference for coded
procedural dressing — NOT textures, NOT skyboxes. Spec: `BIOME-ENVIRONMENT-REWORK.md`
(seven-layer identity law, hazard scale law, screenshot-blind acceptance).

## Files / raw URLs (after unzip into repo `reference/biomes/` and push)
- `01-outpost-scrap-flats.jpg` — https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/biomes/01-outpost-scrap-flats.jpg
- `02-glow-moss-barrens.jpg` — https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/biomes/02-glow-moss-barrens.jpg
- `03-ashen-timberlands.jpg` — https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/biomes/03-ashen-timberlands.jpg
- `04-sporewood-wetlands.jpg` — https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/biomes/04-sporewood-wetlands.jpg
- `05-acidic-sludge-basins.jpg` — https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/biomes/05-acidic-sludge-basins.jpg
- `06-sunken-reactor-ruins.jpg` — https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/biomes/06-sunken-reactor-ruins.jpg

Raw pattern: `https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/biomes/<file>`

## Playground pull instruction
For the biome being built, fetch its plate and match: dominant palette family,
ground pattern, flora silhouettes, structure family, landmark silhouette, hazard
read and scale, fog color. Build all of it as coded procedural instanced meshes
under the always-on PS1 pipeline. The plate's floating-slab diorama framing and
polished finish are generator drift — ignore both; ground continues to fog,
finish is PS1 vertex-snap/dither per spec. Acceptance: screenshot-blind test,
hazard coverage law, F3 biome report (spec §6). Report drift explicitly.

## Drift disclosure (verified visually 2026-12-29)
- All six: polished modern low-poly diorama slabs with cliff edges; PS1 wobble/
  dither/chunky texture largely absent. Identity (palette/flora/landmark/hazard)
  reads correctly and distinctly per biome — that is what the plates are for.
- 01: rust shares dominance with indigo; drop-pod not distinct. Spark vents
  correct — arcing grates, no lava/geysers/cones.
- 02: caps mauve-purple vs pale spec; few black pillar props; faint glyph-like
  marks on elder stalk.
- 03: elder canopy cropped top; smoke = bluish dither pillars.
- 04: hive-mound crown cropped, reads partly as giant cap.
- 05: mortar pods cauldron-like with purple; unrequested giant skull right;
  pools slightly glossy vs opaque.
- 06: flooding reads wet ground, not half-sunk; arcs strike ground vs
  pylon-to-pylon; extra purple coral vegetation.
- Scale figures are generic tiny figures, not the feline protagonist.
