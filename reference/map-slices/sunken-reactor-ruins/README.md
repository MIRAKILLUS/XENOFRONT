# XENOFRONT — Sunken Reactor Ruins 9-Slice Map Reference (v1, 2026-12-29)

Full minimap = 3x3 grid; one slice image per square; slices stacked
read top-to-bottom as one map. Style anchor: `reference/biomes/06-sunken-reactor-ruins.jpg`.
Spec: `BIOME-ENVIRONMENT-REWORK.md` §3.6. Plates are identity/layout reference, not textures.
Finish is TRUE PS1 low-poly render: chunky triangles, flat shading, ordered
dither, low-res nearest-neighbor textures — build to that read under PS1 pipeline.

## Grid
```
r1: [Flooded Yard]        [Landing]       [Capacitor Field]
r2: [Mech Husk Lanes]     [Arc Crossroads][Walkway Vault]
r3: [Cooling Tower Approach][Reactor Core][Arc Lattice Arena]
```
Density rises downward: outer (r1 flooded yards, single pylons, teaching)
-> mid (r2 pylon pairs, mech-husk cover lanes) -> core (r3 dome apron,
arc lattice around elite ground). Variation is by role, never recolor:
one palette/fog/flora family across all nine — gunmetal `#2E3540`,
slate blue `#3E5A78`, arc cyan `#4FD8FF`, warning amber `#E8A33C`,
blue-grey fog `#33404E`; flooded deck plating, cable runs, arc pylons,
capacitor totems, cable-vines with glowing nodes, mech husks, cooling
towers, walkway spans; landmark cracked reactor dome with cyan core breach.

## Road logic
Main road: landing (r1c2, enters top-center) -> arc crossroads (r2c2)
-> reactor core (r3c2, dome terminus, no bottom exit). Branches exit
left/right edge-centers to side squares; side columns connect vertically
(r1c1-r2c1-r3c1, r1c3-r2c3-r3c3) forming loops. Road exits are at frame
edge-centers so neighboring slices align; ground and road continue
off-frame — no floating slab, no cliff island.
Hazard: arc discharge fields between paired pylons — timed cycle
(2.2s charge glow ramp -> 0.4s discharge, 7% max HP + energy -15),
large scorched-ring zones radius 2.5-3u with raised rims, jagged cyan
arcs. Fields flank roads, safe lane always exists, safe to cross on charge.

## Files / raw URLs
Pattern: https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/map-slices/sunken-reactor-ruins/<file>
r1c1-flooded-yard.jpg, r1c2-landing.jpg, r1c3-capacitor-field.jpg,
r2c1-mech-husk-lanes.jpg, r2c2-arc-crossroads.jpg, r2c3-walkway-vault.jpg,
r3c1-cooling-tower-approach.jpg, r3c2-reactor-core.jpg,
r3c3-arc-lattice-arena.jpg, contact-sheet-3x3.jpg (montage), manifest.json.

Playground pull instruction: pull each slice from the raw pattern above and
build each grid square to match its slice — palette, ground pattern,
flora/structure silhouettes, hazard read, road entry/exit edge-centers —
as coded procedural meshes under PS1 pipeline.

## Drift disclosure
- All nine slices 1024x1024 square; contact sheet 1536x1536.
- First pass came back polished painted-facet diorama (anchor finish);
  rejected and regenerated anchor-free to true PS1 render. r1c2/r2c2
  regenerated again for exact edge-center plus-sign road topology.
- Road exits near edge-centers, not pixel-exact, on diagonal slices:
  r1c1 right exit below center, r1c3 left exit above center, r2c1/r2c3
  side exits diagonal, r3c1 right exit low, r3c3 top/left exits diagonal.
  r1c2 and r2c2 exits are exact edge-centers; r3c2 top entry exact,
  no bottom exit. Topology (which edges) is correct in all nine.
- Camera slightly more top-down on r1c2/r2c2 than the diagonal slices.
- Small purple crystal cones (from anchor flora, not in §3.6 techno-organic
  flora list) remain in r1c1 and r3c2; build cable-vines instead.
- Arc fields read as pylon-to-ground strikes in several slices rather
  than strictly pylon-to-pylon spans; r2c1 shows the paired span clearly.
  Build paired-pylon fields per spec.
- r3c2 dome smaller than landmark scale vs anchor; build dome dominant.
  r1c2 landing dome silhouette through fog did not survive regen.
