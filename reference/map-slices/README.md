# XENOFRONT — 9-Slice Map References v2 (2026-12-29)

All 12 biomes as 3x3 minimap slice sets: one image per square, read top-to-bottom.
Contest 6 ship; silhouette 6 forged full, may ship if time allows.
Scrap Flats was the approved test (roads imperfect, works as reference); the other
11 follow its format in TRUE PS1 style: chunky low-poly, flat shading, dither,
low-res textures — not painted facets, not polished diorama. Several sets enforce
the PS1 finish in post (downscale/quantize-dither/nearest upscale); disclosed per biome.

## Road logic (all biomes)
Landing r1c2 top-center -> r2c2 crossroads -> r3c2 core terminus (no bottom exit).
Branches exit left/right edge-centers; side columns loop vertically. Density rises
downward; distinct role per square; hazard flanks roads, safe lane always exists.
Road exits near edge-centers, not pixel-exact — topology correct; build at true centers.

## Biomes
- Outpost Scrap Flats (`scrap-flats/`, contest) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Glow-Moss Barrens (`glow-moss-barrens/`, contest) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Ashen Timberlands (`ashen-timberlands/`, contest) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Sporewood Wetlands (`sporewood-wetlands/`, contest) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Acidic Sludge Basins (`acidic-sludge-basins/`, contest) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Sunken Reactor Ruins (`sunken-reactor-ruins/`, contest) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Bioluminescent Canopy (`bioluminescent-canopy/`, silhouette-may-ship) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Resonance Crystal Chasm (`resonance-crystal-chasm/`, silhouette-may-ship) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Static Storm Dunes (`static-storm-dunes/`, silhouette-may-ship) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Cryo-Spore Tundra (`cryo-spore-tundra/`, silhouette-may-ship) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Obsidian Rift Wastes (`obsidian-rift-wastes/`, silhouette-may-ship) — 9 slices + contact-sheet-3x3.jpg + README + manifest
- Abyssal Hive Rim (`abyssal-hive-rim/`, silhouette-may-ship) — 9 slices + contact-sheet-3x3.jpg + README + manifest

## Raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/<biome>/<file>
Full per-file URLs in manifest.json (master) and each biome manifest.

## Playground pull instruction
Build each grid square to match its slice — palette, ground pattern, flora/structure
silhouettes, hazard read, road entry/exit edge-centers — as coded procedural meshes
under the always-on PS1 pipeline. Slices are layout/identity reference, not textures.
Contest biomes first; silhouette biomes only if time allows after contest gates pass.

## Known drift (detail in per-biome READMEs)
- Scrap Flats predates PS1-style law: polished finish, 8x 16:9 + 1 square slice.
- Abyssal Hive Rim r3c2: Overmind blocks top road, side stubs disconnected — regen candidate.
- Exits near-not-exact everywhere; some hazards/palettes slightly off-spec per biome README.
- Aspect/size varies by biome (960-1600px); contact sheets uniform per biome.

## Repo staging
Unzip xenofront-map-slices-v2.zip into repo `reference/` (creates reference/map-slices/...),
commit, push, verify one raw URL per biome returns 200.
