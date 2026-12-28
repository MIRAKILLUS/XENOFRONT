# XENOFRONT — UI Chrome PNG Assets

33 transparent PNGs (31 requested + 2 bonus: `misc/close-button.png`, `biomes/biome-hive-rim.png`), designer vinyl-grit alien space-tech style matching the 98-icon set: dark indigo-slate, cyan circuit trim, lime bioluminescent accents. Generated 2026-12-28 as magenta-background sheets, sliced by connected components, magenta-keyed to alpha with despill. Source sheets in `_sheets/` (not shipped in zip).

**Load from GitHub:** `https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/ui-png/<path>`
e.g. `https://raw.githubusercontent.com/MIRAKILLUS/XENOFRONT/main/ui-png/frames/panel-frame.png`

## Frames — `frames/` (9-slice via CSS `border-image`)
| File | Size | Use | `border-image-slice` |
|---|---|---|---|
| `panel-frame.png` | 1024×708 | Full-canvas screen / panel background | `14% 9% fill` |
| `header-banner.png` | 1024×422 | Screen title header plate | `26% 9% fill` |
| `mission-card-frame.png` | 512×755 | Tutorial mission card (star emblem top) | `13% 15% fill` |
| `tooltip-frame.png` | 512×346 | Hover tooltip / long-press sheet background | `20% 11% fill` |
| `siege-banner.png` | 1024×372 | Red Alert siege banner (text over center) | `30% 11% fill` |

Example:
```css
.panel{border:28px solid transparent;border-image:url(.../frames/panel-frame.png) 14% 9% fill / 28px stretch;background:none}
```
Note: panel/tooltip centers are **opaque dark glass**, not translucent — content sits on top; do not expect the 3D view to show through the center.

## Buttons & tabs — `buttons/` (512×~233, no baked text)
`button-normal.png`, `button-hover.png` (bright cyan), `button-pressed.png` (inset, lime trim), `button-disabled.png` (grey), `tab-active.png` (bright cyan), `tab-inactive.png` (dim).
Use as `background-image` with `background-size:100% 100%` for fixed-size buttons, or 9-slice `border-image-slice:24% 13% fill` with ~18px border width when stretching wide. Text is HTML centered on top.

## Rarity tiles — `rarity/` (384×384)
`frame-standard.png` (white), `frame-tuned.png` (cyan), `frame-prototype.png` (gold), `frame-anomaly.png` (orange/violet spiked). Dark opaque center: place the item icon **on top** (absolutely positioned, ~62% of tile size, centered), tile as background. Do not put icon behind the frame.

## Bars — `bars/`
`bar-hp.png` (lime), `bar-shield.png` (cyan), `bar-xp.png` (violet), `bar-threat.png` (red-orange) — 768×~344. `bar-craft.png` (amber) 1024×319.
**Important:** the fill level is baked in (~70–80% for hp/shield/xp/threat, ~45% craft) and the track is chunky/tall. Do not stretch to represent value. Recommended: use as a decorative track/frame at fixed height (~28–40px, `object-fit:cover` center-cropped or `background-size:100% 100%` squashed vertically), and overlay a CSS gradient fill clipped by width % inside the inner track area (inset ~9% sides, ~30% top/bottom) — or mask the PNG with `clip-path: inset(0 X% 0 0)` over a dark track div for a literal draining bar. Segment ticks are baked in.

## Biome cards — `biomes/` (1024×~637, no text)
`biome-scrap-flats.png`, `biome-glow-moss.png`, `biome-ashen-timberlands.png`, `biome-sporewood.png`, `biome-sludge-basins.png`, `biome-reactor-ruins.png`, `biome-locked.png` (padlock silhouette), bonus `biome-hive-rim.png` (Abyssal Hive Rim, endgame). Use as card background (`background-size:cover`), name/materials as HTML overlay with bottom gradient for legibility. Style note: these read painterly-realistic, richer than the vinyl icons — intentional for expedition select.

## Logo — `logo/xenofront-logo.png` (1600×412)
XENOFRONT wordmark, indigo-slate metal, cyan circuits, lime cracks, star in both O's, claw slashes over "FR". Transparent. Title/loading/menu header. Keep aspect ratio; min display width ~280px for legibility.

## Misc — `misc/`
- `loot-beam.png` 320×531 — cyan loot beam with base ring; sprite/billboard over drops, tint via CSS filter/hue-rotate per rarity, animate opacity/scaleY.
- `scrollbar-thumb.png` 128×391 — `::-webkit-scrollbar-thumb` background, or custom scrollbar; stretch vertically.
- `jukebox-pill.png` 768×277 — music player pill (play triangle + equalizer baked at left); track name as HTML text right of the icon area; whole pill clickable.
- `close-button.png` 256×256 (bonus) — round cyan X; screen close button, 40–48px display.

## Honest caveats
- Bars: baked fill + tall chunky track (see usage above) — the weakest assets for literal value display.
- Buttons and tabs share near-identical silhouettes; state is told by glow/color only.
- Panel frame corners are ornate; 9-slicing very small panels (<320px) will crowd the ornaments — use tooltip-frame for small surfaces.
- Faint glow tint may remain on semi-transparent edges (loot beam especially); designed for dark backgrounds.
