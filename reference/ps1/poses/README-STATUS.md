# XENOFRONT PS1 weapon pose sheets — status

Target: 8 weapons x IDLE/LMB/RMB x ISOMETRIC/SIDE = 48 single-pose generations,
composited per weapon as labeled 3x2 `<weapon>-ps1-poses.jpg`
(rows IDLE/LMB/RMB, columns ISOMETRIC/SIDE), views in `_views/`.

Anchors: `../../pose-references/<weapon>-poses.jpg` (use only the named panel)
+ `../../reference-turnarounds/weapons/<weapon>-turnaround.jpg` (omit red grip dots).

Style law: TRUE PS1 low-poly render — chunky triangles, flat shading, vertex snap,
affine warp, ordered dither, low-res nearest textures, bold silhouette.
NOT digital painting, NOT modern smooth 3D. Lime feline, tall cyan-circuit ears,
yellow star pupils seated flush in head (never floating), forked cyan tail,
no cheek bandage, dark training suit. Grips seated in palm, no floating.
Weapon laws: bat-maul holo-shield upright vertical on left forearm; twin-fangs
angled back along forearms in idle; pulse-carbine two-hand, flat side to body
low-ready in idle; arc-staff shaft seated in palm; two-hand holds for carbine,
scattergun, bow, spear, staff, maul.

## Done and visually verified (4/48)
- _views/claws-idle-isometric.jpg — upright ready, gauntlets seated
- _views/claws-lmb-isometric.jpg — wide lunge, one claw raked low, other cocked back
- _views/claws-rmb-isometric.jpg — deep pounce lunge, both claws thrust down-forward
- _views/claws-idle-side.jpg — strict side profile facing left, one eye visible

Drift disclosure: faceted low-poly with visible dither/pixel texture, but cleaner
and higher-resolution than a true PS1 affine-warp render; idle/side show 2 blades
per hand clearly (third occluded). Pupils seated, ears/tail/suit correct, no float.

## Remaining (44) — image tool caps each response at 4 generations
Next batch: claws-lmb-side, claws-rmb-side (then composite claws sheet),
bat-maul-idle-isometric, bat-maul-lmb-isometric.
Then per weapon in order bat-maul, twin-fangs, scrap-spear, pulse-carbine,
scattergun, arc-staff, spore-bow: idle/lmb/rmb x isometric/side, composite
labeled 3x2 sheet via PIL after each weapon's 6 views verify.
No weapon sheet composited yet — claws is 4/6.

## COMPLETE 2026-12-29 — 48/48 views, 8 sheets
All weapons done: claws, bat-maul, twin-fangs, scrap-spear, pulse-carbine,
scattergun, arc-staff, spore-bow — idle/lmb/rmb x isometric/side in _views/
(<weapon>-<pose>-<view>.jpg), composited labeled 3x2 <weapon>-ps1-poses.jpg
(1280x2152, rows IDLE/LMB/RMB, cols ISOMETRIC/SIDE). Each batch visually
verified distinct; regens: pulse-carbine-rmb-side (kneeling, was too close to
LMB), spore-bow-lmb-isometric (half-draw, was full-draw like RMB).
Drift: faceted low-poly but cleaner/higher-res than true PS1 affine render;
first 4 claws views light background, rest dark; twin-fang blades long/scythe;
spear blade oversized/shaft short; arc-staff tail banded/segmented; ears lime
with cyan circuit (not solid cyan); scattergun LMB-iso muzzle flash present.
Grips seated, shield upright, pupils seated, no bandage/float verified.
