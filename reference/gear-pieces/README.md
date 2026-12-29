# XENOFRONT Gear Piece References v1

15 sets x 8 slots (weapon, off-hand, head, chest, gloves, belt, legs, ankle-rings), T3 exploded piece sheets. Full-body T1/T3/T5 set sheets remain in reference/sets/.

## Raw URLs (after GitHub push to reference/gear-pieces/)

- bulwark (titan-alloy): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/bulwark-pieces.jpg
- siegebreaker (titan-alloy): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/siegebreaker-pieces.jpg
- aegisforge (titan-alloy): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/aegisforge-pieces.jpg
- ghoststep (bio-weave): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/ghoststep-pieces.jpg
- venomcourt (bio-weave): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/venomcourt-pieces.jpg
- thornveil (bio-weave): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/thornveil-pieces.jpg
- overcharge (phase-shield): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/overcharge-pieces.jpg
- mirrorcoat (phase-shield): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/mirrorcoat-pieces.jpg
- stormcell (phase-shield): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/stormcell-pieces.jpg
- executioner (voidweave): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/executioner-pieces.jpg
- bloodmoon (voidweave): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/bloodmoon-pieces.jpg
- gravepact (voidweave): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/gravepact-pieces.jpg
- pride-protocol (swarmtech): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/pride-protocol-pieces.jpg
- hivewright (swarmtech): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/hivewright-pieces.jpg
- scrapcourt (swarmtech): https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/reference/gear-pieces/scrapcourt-pieces.jpg

## Playground pull instructions (paste to Google AI Studio)


Rebuild worn gear as layered procedural Three.js meshes from these references, not guessed: for the equipped set, fetch its piece sheet raw URL above plus its full set sheet (reference/sets/<set>.jpg), and match per-slot silhouette, family material, set motif and accent exactly. Chest+pauldrons carry primary motif; belt carries secondary motif. Tier changes construction (T1 dented/straps/no glow, T3 fitted motif complete, T5 silhouette-extending elements+strong emissive), never recolor alone. Rarity is frame/edge glow only. Laws: tall ears always free (no helmets), ankle rings only with talons free (no boots), one solid body, Executioner straight guillotine frames only, Hivewright mechanical hex drones only, venom vials Venomcourt only, Overcharge copper coils vs Stormcell glowing cylinders never swapped, Bloodmoon halo T5 only, Scrapcourt no staff motif. Mixed sets keep each piece's own identity. Acceptance: screenshot matrix 15 sets at T3 in creation + in-game isometric, grayscale silhouette check per family, F3 manifest missing=0 fallback=0.

## GitHub push (MIRAKILLUS, local)
Unzip xenofront-gear-pieces-v1.zip into ~/XENOFRONT/reference/gear-pieces/ (plus manifest.json), then git add reference/gear-pieces && git commit && git push. Verify one raw URL returns 200 before sending Studio the pull instructions.

## Drift report (verified by viewing each sheet)
All 15: exactly 8 labeled isolated pieces, no body, no boots, no helmets. Motif separations held: Siegebreaker no shield, Aegisforge no battlements, Venomcourt vials only, Thornveil no vials/crown, Overcharge coils only, Mirrorcoat no coils/batteries, Stormcell cylinders only, Executioner straight blades only, Bloodmoon no halo, Hivewright mechanical drones only, Scrapcourt no staff.
Minor drift: sheet dimensions/aspect vary; some chest pieces elongated/torso-shaped (empty armor); Phase-Shield gloves five-finger gauntlets not paw gloves; Ghoststep chest narrow/asymmetric, portrait sheet; Venomcourt crown large/antler-like; Thornveil hood ear slits unclear, belt skirt-like; Hivewright back-hive and Scrapcourt crown/cape lean T4 scale; Bulwark head visor-plate+ring; Siegebreaker leg ankle plate borders foot guard (feet open); Aegisforge core slightly off-center; Mirrorcoat legs shin-heavy; Executioner hood slits as peaks, chest long; Bloodmoon weapon guard fangs curve (blade straight); Gravepact legs taper closed at bottom (no boots). None break motif law; Playground must follow text laws over these quirks.
