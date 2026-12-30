# XENOFRONT Threat References v1

18 sheets: per contest biome (6) — elite turnaround, guardian turnaround,
commons grouped sheet. Spec: `THREAT-EXPANSION.md` (roster, roles, scaling,
telegraph/death-cleanup law, contest slice vs silhouette).

## Reference style law (designer, 2026-12-29)
LOW-POLY, TRUE PS1 render look: chunky triangles, vertex snap, affine warp,
dither, low-res nearest textures. NOT painted-facet digital painting, NOT
smooth low-poly illustration. Each angle truly distinct: front / true profile
side / true rear back — repeated angles are failure and regenerate.
Every creature carries an exile trace (feline ear, tail, Pride gear fragment):
monstrosities are exiles who stopped fighting.

## Raw URLs (after GitHub push to reference/threats/)
Pattern: `https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/threats/<file>`
Files: commons-{scrap-flats,glow-moss,ashen-timberlands,sporewood,sludge-basins,reactor-ruins}.jpg,
elite-{riveted-confessor,abbess-undercap,widow-of-cinders,brood-cantor-prime,sulfur-abbot,saint-of-the-breach}.jpg,
guardian-{mother-of-wrecks,pale-choir,ember-hollow,chitin-matriarch,drowned-cartilage,breach-mother}.jpg,
contact-sheet.jpg, manifest.json.

## Playground pull instruction (paste to Google AI Studio)
Build threat bodies as coded procedural meshes from these references, not
guessed: for the biome being built, fetch its commons + elite sheets (guardian
sheet for Chitin Matriarch boss; other guardians silhouette/card only) and
match silhouette, palette, exile trace, and back-profile construction from the
true rear view. Side view governs depth/limb placement. PS1 pipeline always-on.
Roles/telegraphs/scaling/death-cleanup per THREAT-EXPANSION.md. Acceptance:
grayscale silhouette ID, screenshot-blind biome ID from threats ≥5/6, F3
ghostEntities=0, manifest missing/fallback 0, NOT DONE reported explicitly.

## GitHub push (MIRAKILLUS, local)
Unzip xenofront-threats-v1.zip into ~/XENOFRONT/reference/threats/, then
git add reference/threats && git commit -m "threat references" && git push.
Verify one raw URL returns 200 before sending Studio the pull instruction.

## Drift report (verified by viewing)
Angles: all 12 turnarounds verified front / true profile / true rear, no
repeated three-quarter (Pale Choir profile regenerated after a repeat catch).
Style: PS1 crunch/dither holds; geometry density on Mother of Wrecks + Scrap
commons denser than strict PS1 poly budget (texture PS1, modeled detail high).
Per-sheet minor drift: Confessor heart literal heart-crystal; Mother invented
spires/banner emblem, womb front-low in profile; Abbess ears small, bold cap
spots; Pale Choir ring reads bowed heads not full torsos, violet-heavy;
Glow-Moss commons violet-heavy, Lanternbearer extra ears under cap, Drifter
tail feathery; Widow ember heart pale-gold; Ember Hollow skull-mask head,
dim core; Brood Cantor egg-sac solid not translucent; Matriarch scale figure
illegible, chartreuse muted; Sporewood commons Cantor two-legged, Husk face
prominent; Sulfur Abbot censer pot-like; Drowned Cartilage cavity dark;
Sludge commons Crustling cute turtle-cat, Mortarback pod pot-like; Saint face
white vs gunmetal, halo stone-like; Breach Mother ears oversized/cat-head
read; Reactor commons Husk pauldron iridescent, Revenant pilot not deeply
fused. Aspect ratios vary (1792×1344 to 2320×1088). None break silhouette,
palette-family, or exile-trace law; text spec governs over quirks.
