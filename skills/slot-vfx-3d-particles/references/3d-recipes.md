# Tested 3D recipes

Each recipe here was built from the slot-vfx-3d-particles rules and checked from the front, three-quarter, side and top cameras on a 1280×720 canvas with the ground line at y 520. Positions are canvas pixels with the effect centred at x 640. Every layer has `particle.emitter3d` `{ "enabled": true }` plus the depth shown. Alpha lists are the colour-ramp alpha stops from birth to death. Sizes are px. Tune them to the scene and art style; these are starting points, not required values.

## Textures used

All textures were drawn procedurally (white RGB with the shape in alpha unless noted, so the ramp colours them) and imported with `slotfx_import_asset`:

- **Smoke puff** (128 px): a soft disc whose edge is pushed in and out by fractal noise, with a second noise breaking up the inside. Billowy, not a clean circle.
- **Shock ring** (256 px): a thin bright ring at about 82% of the radius with a softer band just inside it, lightly broken by noise.
- **Dust ring** (256 px): a wide soft band at about 72% of the radius, strongly broken by noise.
- **Flame tongue** (128 px): a teardrop pointing up, narrow tip, noisy edge, brighter at the base.
- **Rock chip** (128 px): an irregular 7-sided polygon with grey-brown RGB shading lit from the top left (not white).
- **Gold coin** (128 px): a gold disc with a rim, shaded in RGB.
- **Glint** (128 px): a four-point star with a small round core.
- **Magic circle** (512 px): two outer rings with tick marks, a band of short rune strokes, an inner ring pair, a hexagram and a small centre ring. Keep lines at least about 1% of the width: thinner lines break into dashes when the card is seen at a low angle.
- **Bolt mask** (64×256): a jagged vertical line with a faint halo, used as an emission image, not as a sprite.

Untextured layers use the default soft dot.

## Ground slam (one shot, 1.5 s)

| Layer | Setup | Depth |
| --- | --- | --- |
| Flash | y 460, 1 burst at 0, life 0.09, size 240 → 340, alpha 1 → 0, additive | none (faces the camera) |
| Fire puffs | smoke puff, y 490, burst 14 at 0, life 0.5, speed 240 ± 110, angle 90 ± 150, damping 5, size 70 → 150, random spin, fire ramp alpha 0.9 → 0, additive | thickness 40 |
| Shock ring | shock ring, y 518, burst 1 at 0, life 0.35, size 60 → 640, alpha 0.95 → 0.6 → 0, additive | flat, facingTilt x 90 |
| Dust ring | dust ring, y 516, burst 1 at 0.03, life 0.9, size 140 → 720, random spin, brown-grey, alpha 0.6 → 0.35 → 0, normal | flat, facingTilt x 90 |
| Debris | rock chip, y 510, burst 18 at 0.02, life 1.6, speed 650 ± 250, angle 90 ± 70, gravity y 1500, damping 0.3, separate sizes 26×17 → 24×16, normal | thickness 30, tumble 500 ± 300 |
| Sparks | default dot, y 510, burst 40 at 0, life 0.7, speed 900 ± 400, angle 90 ± 85, gravity y 1200, damping 1.5, Face Direction, Stretch With Motion 0.004, separate sizes 26×6 → 10×3, additive | thickness 20 |
| Smoke | smoke puff, ring 40–110 outward at y 505, burst 12 at 0.12 (start age spread 0.1), life 2.2, speed 160 ± 60, gravity y −40, damping 2.2, size 110 → 280, random spin, end spin 40, grey alpha 0 → 0.32 → 0, normal | tilt x 90, jiggleZ 20 |
| Ground light | y 517, burst 1, life 0.6, size 320 → 380, orange alpha 0.5 → 0, additive | flat, facingTilt x 90 |

A floor path collider at y 520 (bounciness 0.35, friction 0.35) makes the debris and sparks bounce. The smoke rings out along the ground because its ring is tilted flat.

## Magic circle summon (3 s)

| Layer | Setup | Depth |
| --- | --- | --- |
| Circle | magic circle, y 518, burst 1, life 2.9, size 440, spin 0 → 50, cyan alpha 0 → 0.95 → 0.95 → 0.9 → 0, additive | flat, facingTilt x 90 |
| Inner circle | magic circle, y 517, burst 1 at 0.15, life 2.7, size 230, spin 0 → −90 (counter-rotating), alpha 0 → 0.8 → 0, additive | flat, facingTilt x 90 |
| Ground glow | y 519, burst 1, life 2.9, size 600, blue alpha 0 → 0.3 → 0.3 → 0, additive | flat, facingTilt x 90 |
| Column | default dot, circle radius 40 at y 510, rate 170 from 0.25 s for 2.4 s, life 0.9, speed 40 ± 30, angle spread 360, gravity y −1100, damping 0.4, size 60 → 130, cyan alpha 0 → 0.08 → 0.1 → 0.07 → 0, additive | tilt x 90, thickness 0 |
| Motes | ring 60–210 at y 516, rate 40, life 1.4, speed 10, gravity y −160, damping 0.5, turbulence 30, size 8 → 2, additive | tilt x 90, jiggleZ 30 |
| Glints | glint, ring 200–210 at y 514, rate 7, life 0.45, size 46 → 10, spin, additive | tilt x 90 |

The column is many soft sprites rising from a flat disc, not one tall card, so it holds up from above. Its sprites start invisible and fade in after they leave the ground, so their lower halves do not show below the circle.

## Dust tornado (loop)

| Layer | Setup | Depth |
| --- | --- | --- |
| Funnel | smoke puff, ring 20–50 outward at y 510, rate 55, life 2.4, speed 10, tangential 240, radial −55, damping 2, gravity y −420, size 40 → 200, spin, sand alpha 0 → 0.3 → 0.22 → 0, normal, prewarm 2.5 | tilt x 90, thickness 0 |
| Wind streaks | default dot, ring 30–60 outward, rate 70, life 1.4, speed 10, tangential 400, radial −420, damping 2, gravity y −450, Face Direction, Stretch With Motion 0.02, size 9 → 3, pale alpha 0 → 0.9, normal | tilt x 90, thickness 0 |
| Debris | rock chip, ring 30–70 outward, rate 14, life 2, tangential 380, radial −330, damping 2, gravity y −380, separate sizes 22×14 → 14×9, normal | tilt x 90, thickness 0, tumble 360 ± 200 |
| Base dust | smoke puff, ring 40–120 outward at y 514, rate 20, life 1.4, speed 60, tangential 200, damping 1.5, gravity y −30, size 60 → 150, alpha 0 → 0.35, normal | tilt x 90, thickness 0 |
| Ground ring | dust ring, y 518, rate 1.2, life 1.6, size 260 → 380, spin 200, alpha 0 → 0.4, normal | flat, facingTilt x 90 |

The funnel widens with height because its inward pull (−55) is weaker than its circling speed needs; the streaks and debris have a stronger pull and stay closer to the core. All radial and tangential settings use the emitter as their origin.

## Coin fountain (loop)

| Layer | Setup | Depth |
| --- | --- | --- |
| Coins | gold coin, y 500, rate 22, life 2.4, speed 950 ± 180, angle 90 ± 22, gravity y 1700, damping 0.2, size 34, alpha 1 → 1 → 0, normal, prewarm 2 | thickness 30, tumble 540 ± 260 |
| Glints | glint, rectangle 380×420 centred at y 260, rate 14, life 0.35, size 40 → 6, spin, additive | thickness 380 |
| Burst light | y 490, rate 6, life 0.5, size 160 → 220, warm alpha 0.35 → 0, additive | none |
| Floor light | y 518, rate 1, life 2, size 520, gold alpha 0.25–0.3, additive, max 3 | flat, facingTilt x 90 |

With a floor collider the coins land and bounce. Tumbling turns each coin edge-on part of the time, which is what makes it read as a coin rather than a dot.

## Shield dome (loop)

| Layer | Setup | Depth |
| --- | --- | --- |
| Rim | shock ring, centre y 350, rate 2, life 1.2, size 372 → 380, cyan alpha 0 → 0.55 → 0, additive, max 4 | none (faces the camera) |
| Body | default dot, centre y 350, rate 2, life 1.2, size 380, blue alpha 0 → 0.18 → 0, additive | none |
| Shell sparks | orbit emitter (Emitter Type 1, outer radius 180, inner 176, spin 30), rate 160, life 0.7, size 9 → 2, alpha 0 → 1 → 0, additive | none (an orbit is a sphere shell in 3D) |
| Contact ring | shock ring, y 518, rate 1.5, life 1.2, size 280 → 420, alpha 0.7 → 0, additive | flat, facingTilt x 90 |

The rim is a ring texture facing the camera at the sphere's diameter, so the dome has a bright outline from every side. The sparks show the surface.

## Lightning strike (one shot)

| Layer | Setup | Depth |
| --- | --- | --- |
| Bolt | Emission Shape image (the bolt mask, scale 2.2), centred at y 236, bursts of 900 at 0, 0.09 and 0.16, life 0.07, speed 0, size 6 → 5, white alpha 1 → 0.7, additive, max 2000 | thickness 6 |
| Bolt glow | the same mask and bursts with 120 particles, size 44 → 40, blue alpha 0.22 → 0.12, additive | thickness 6 |
| Impact flash | y 490, bursts of 1 at 0, 0.09, 0.16, life 0.1, size 200 → 240, alpha 0.9 → 0, additive | none |
| Shock ring | shock ring, y 518, burst 1, life 0.3, size 40 → 460, additive | flat, facingTilt x 90 |
| Sparks | default dot, y 512, burst 36, life 0.8, speed 700 ± 300, angle 90 ± 80, gravity y 1400, damping 1.2, Face Direction, Stretch With Motion 0.012, size 7 → 3, additive | thickness 10 |
| Scorch | smoke puff, y 519, burst 1 at 0.02, life 2.6, size 240, near-black alpha 0.95 → 0.85 → 0, normal | flat, facingTilt x 90 |
| Embers | y 516, burst 14 at 0.05, life 1.4, speed 60, gravity y −60, turbulence 40, size 6 → 2, additive | thickness 80, jiggleZ 40 |
| Smoke | smoke puff, y 490, burst 8 at 0.12, life 2, speed 60, gravity y −60, size 70 → 180, spin, alpha 0 → 0.35, normal | thickness 60, jiggleZ 20 |

The bolt is made of particles sitting on the mask's pixels, so it is a real shape in the scene: from above it shortens toward the impact instead of running past it. Three quick bursts give the flicker.

## Fire (loop)

| Layer | Setup | Depth |
| --- | --- | --- |
| Tongues | flame tongue, Emission Shape cone (radius 42) at y 505, rate 60, life 0.65, speed 230 ± 50, angle 90 ± 12, gravity y −260, damping 2.5, turbulence 60, Face Direction with texture rotation −90, separate sizes 150×80 → 90×34, fire ramp alpha 0 → 0.45 → 0.45 → 0.32 → 0.14 → 0, additive | jiggleZ 40 |
| Core | Emission Shape sphere (radius 22) at y 495, rate 30, life 0.35, speed 80, gravity y −200, size 70 → 20, white-yellow alpha 0 → 0.35 → 0, additive | none |
| Embers | sphere radius 40 at y 460, rate 16, life 1.8, speed 70, gravity y −160, turbulence 70, Face Direction, Stretch With Motion 0.012, size 6 → 2, additive | jiggleZ 70 |
| Smoke | smoke puff, sphere radius 35 at y 350, rate 7, life 3, gravity (20, −60), size 70 → 200, spin, dark alpha 0 → 0.3 → 0, normal | jiggleZ 30 |
| Heat glow | y 450, rate 2, life 1.2, size 300, orange alpha 0 → 0.15 → 0, additive | none |
| Floor light | y 518, rate 2, life 1.2, size 340 → 360, orange alpha 0 → 0.42 → 0, additive | flat, facingTilt x 90 |

The sphere and cone emission shapes are already volumes in 3D, so this fire needs no thickness. Face Direction points each tongue along its flight; the texture rotation turns the tongue art (drawn pointing up) to match.

## Earlier tested starting points

- **Campfire from a 2D recipe:** flame and heart rectangles with `thickness` about their width (80 for a 90 px fire) and `jiggleZ` 50–80; body alpha peaks about 0.6; embers `thickness` 90, `jiggleZ` 70; smoke `thickness` 70, `jiggleZ` 40; a flat floor light (about 300 px, additive, alpha about 0.45) at the ground line.
- **Explosion from a 2D recipe:** fireball, flash and sparks as camera-facing spheres (360 spread); a flat ground dust ring at the floor expanding over about 0.35 s; debris tumbling at 420 ± 240°/s with 20×9 px chips; a smoke burst at 0.3 s with ramp alpha 0 → 0.4 → 0.
- **Portal (vertical, facing the viewer):** swirl from a ring (inner 150, outer 170) launched inward with tangential acceleration about 900 and radial about −260 (origin at the emitter), Face Direction on, `thickness` 6; rim motes on a ring with `thickness` 8; the void as one `facing: "flat"` card; a soft camera-facing glow behind at low alpha. For a portal on the floor, add `tilt.x` 90 to the ring layers and `facingTilt.x` 90 to the void.

## Speed check

Three.js runtime, CPU slowed 4×, median ms per frame including the simulation step, copies spawned as game objects. The run used a software renderer, so it measures CPU cost only, not GPU fill: large soft sprites (smoke, glows, the column) cost more on a real GPU than this shows.

| Effect | Live particles per copy | 1 copy | 10 copies | 50 copies |
| --- | --- | --- | --- | --- |
| Ground slam | about 30 (one shot) | 0.7 | 3.4 | 16.4 |
| Magic circle | about 176 | 0.9 | 5.2 | 26.1 |
| Tornado | about 275 | 1.1 | 6.3 | 33.3 |
| Coin fountain | about 61 | 0.7 | 2.8 | 15.4 |
| Shield dome | about 121 | 0.7 | 2.9 | 15.8 |
| Lightning strike | about 29 (one shot) | 0.7 | 3.1 | 17.8 |
| Fire | about 101 | 0.8 | 4.0 | 21.4 |

Cost follows the live count. For many copies of the tornado or the magic circle, lower the funnel and column rates first and set `farDetail` so distant copies draw fewer particles.
