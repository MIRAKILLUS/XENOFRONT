# XENOFRONT Skill VFX Spec v1 — replace coded primitives (owner verdict 2026-12-29: coded skills look very basic)

Assets: `vfx-png/` — 32 transparent 512×512 PNGs, additive-blend friendly (bright on transparent).
Raw URL: `https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/vfx-png/<name>.png`
Law: no bare geometry (cones/rings/boxes) as skill visuals. Every skill = layered sprite(s) + pooled particles + brief light pulse.

## Core → texture mapping
| Core / skill | Primary sprite | Layering |
|---|---|---|
| Arc Nova | nova-ring + arc-bolt | ring scales 0→radius 250ms fade; bolt strikes center; cyan particles |
| Rail Lance | glow-cyan stretched | beam quad w/ glow-cyan, hit-spark at impact |
| Spore Mortar | glow-green projectile, spore-cloud + poison-splash on land | cloud lingers, splash decal pulse |
| Scatter Burst | muzzle-flash + glow-orange pellets | per-pellet glow, hit-spark |
| Shock Trap | shock-field | ground disc pulse while armed, arc-chain zap on trigger |
| Snare Bloom | snare-vines + spore-cloud | vines scale-up 200ms, hold, sink |
| Sentry Pod / Turret Drone | sentry-muzzle per shot, glow-orange tracer | muzzle 60ms flash |
| Mine Cluster | shock-field small + overdrive-blast on detonate | blink prey-reticle tinted |
| Scrap Hound / Spore Sprite | dash-trail (hound), spore-cloud puff (sprite) | spawn burst hit-spark |
| Gravity Well | gravity-swirl rotating | counter-rotate nova-ring faint, inward particles |
| Stasis Field | stasis-field + nova-ring pale | crystals rise, slow shimmer |
| Prey Mark | prey-reticle over target | pulse scale 1±0.08, red light |
| Repair Pulse | repair-ring | ring expands, + motes rise |
| Overclock | overclock-aura at feet | flame ring loop while active |
| Aegis Dome | aegis-hex | hemisphere shell, hex shimmer, projectile impacts = hit-spark on shell |
| Phase Guard | phase-shield | bubble around player, ripple on block |
| Phase Blink | blink-streak + dash-trail | streak at origin→dest, afterimage fade |
| Grapple Hook | grapple-head + arc-chain line | head sprite travels, chain-textured line |
| Predator/Bulwark/Scavenger Field | field-predator / field-bulwark / field-scavenger | ground ring at radius, slow rotate, edge motes |
| Aspect of the Stray / Bastion | aspect-stray-aura / aspect-bastion-aura | aura sprite behind player, on-kill proc = crit-burst tinted |
| Nova Overdrive | overdrive-blast + nova-ring | full-screen-edge vignette pulse |

## Weapon skills
Claws: dash-trail arcs. Maul: nova-ring ground slam + crit-burst. Twin Fangs: prey-reticle flash + hit-spark. Spear: glow-cyan thrust streak. Carbine: muzzle-flash + glow-cyan. Scattergun: muzzle-flash wide + glow-orange. Arc Staff: arc-chain between targets + arc-bolt. Spore Bow: glow-green charged, poison-splash on hit.

## Generic
hit-spark (every hit, 80ms), crit-burst (crits, 180ms, scale pop), muzzle-flash, glow-{cyan,green,orange,violet} projectiles, dash-trail (dash + Ghoststep decoy), levelup-burst, poison-splash (poison ticks small).

## Implementation rules (perf law)
- Preload all 32 textures in warm-up; zero runtime texture uploads/shader compiles after reveal (F3 acceptance unchanged).
- One shared additive SpriteMaterial pool per texture; pooled sprites (no allocation in combat loop); billboard sprites, ground decals = rotated planes.
- Particles: single pooled Points system, per-skill color/size presets; cap ~600 alive.
- Light pulse: reuse 2 pooled PointLights, intensity decay; no new lights per cast.
- Scale/opacity animation in existing update loop; respect core level (L5 behavior = +1 layer, L10 morph = tint/scale variant), rarity tint via material color.
- Reduced-effects toggle for low-end: halve particles, skip light pulses.

## Acceptance
Cast every core + weapon skill: no primitive geometry visible; layered sprite+particles+light each; FPS ≥120, worst frame <33ms, F3 zero post-reveal compiles/uploads; screenshots: Arc Nova, Aegis Dome, Gravity Well, Overdrive at SWARM density.
