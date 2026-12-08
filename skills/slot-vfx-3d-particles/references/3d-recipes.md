# Tested 3D recipes

Each recipe here was built from the slot-vfx-3d-particles rules and checked from the front, three-quarter, side and top cameras on a 1280×720 canvas with the ground line at y 520. Positions are canvas pixels with the effect centred at x 640. Every layer has `particle.emitter3d` `{ "enabled": true }` plus the depth shown. Alpha lists are the colour-ramp alpha stops from birth to death. Sizes are px. Tune them to the scene and art style; these are starting points, not required values.

## Textures used

All textures were drawn procedurally (white RGB with the shape in alpha unless noted, so the ramp colours them) and imported with `slotfx_import_asset`:

- **Smoke puff** (128 px): a soft disc whose edge is pushed in and out by fractal noise, with a second noise breaking up the inside. Billowy, not a clean circle.
- **Shock ring** (256 px): a thin bright ring at about 82% of the radius with a softer band just inside it, lightly broken by noise.
- **Dust ring** (256 px): a wide soft band at about 72% of the radius, strongly broken by noise.
- **Flame puffs** (128 px, three variants): a soft disc whose edge is pushed in and out by large noise, with finer noise cutting wisps into it. Soft everywhere, no straight edges. (A teardrop flame-tongue texture was tried first and read as hard triangles in 3D; do not use one.)
- **Bolt and shield sheets**: 12-frame spritesheets (4 × 3, 256 px cells) baked from the editor's 2D Lightning and Shield effects, see "Baking a 2D effect into a 3D sprite" below.
- **Rock chip** (128 px): an irregular 7-sided polygon with grey-brown RGB shading lit from the top left (not white).
- **Gold coin** (128 px): a gold disc with a rim, shaded in RGB.
- **Glint** (128 px): a four-point star with a small round core.
- **Magic circle** (512 px): two outer rings with tick marks, a band of short rune strokes, an inner ring pair, a hexagram and a small centre ring. Keep lines at least about 1% of the width: thinner lines break into dashes when the card is seen at a low angle.

- **Mesh textures** (256 px, all tile left-right and top-bottom): **Noise**, soft fractal noise with high contrast; **Streaks**, noise stretched along V into long thin streaks; **Hex**, a pointy-top hex grid with thin bright lines and a faint noisy fill (4 hexes across); **Bolt strip**, a hot narrow core across the middle of U with a soft glow either side, constant along V; **Slash band**, bright at the top edge (V 1, the outer edge of an arc) fading downward, streaked along U.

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

Patterned variant (closer to a game shield): replace Rim and Body with one **Shield sheet** layer: the baked 2D Shield effect (Hex pattern, Aspect 1), centre y 350, rate 1, life 3, max 1, prewarm 3, Sprite Sheet 4 × 3, 12 frames, 12 fps, loop, size 380 (or the sheet's aspect corrected with separate sizes), white alpha 0.9, additive, camera-facing. Keep the shell sparks (outer radius 186, inner 182, rate 120) and the contact ring. A sphere seen from any angle is a circle, so a camera-facing sheet is correct for a dome's outline; only its pattern does not turn with the camera.

## Lightning strike (one shot)

| Layer | Setup | Depth |
| --- | --- | --- |
| Bolt sheet | the baked 2D Lightning effect (vertical, 12 frames), centre y 270 so the bolt's foot meets the ground, burst 1 at 0, life 0.55, size 540, Sprite Sheet 4 × 3, 12 frames, 16 fps, no loop, white alpha 1, additive | none (faces the camera) |
| Impact flash | y 490, bursts of 1 at 0.12 and 0.5 (the strike and the re-strike in the sheet), life 0.12, size 220 → 260, alpha 0.85 → 0, additive | none |
| Shock ring | shock ring, y 518, burst 1 at 0.12, life 0.35, size 40 → 460, lavender alpha 1 → 0.6 → 0, additive | flat, facingTilt x 90 |
| Sparks | default dot, y 512, burst 36 at 0.12, life 0.8, speed 700 ± 300, angle 90 ± 80, gravity y 1400, damping 1.2, Face Direction, Stretch With Motion 0.012, size 7 → 3, additive | thickness 10 |
| Scorch | smoke puff, y 519, burst 1 at 0.14, life 2.6, size 200 → 220, near-black alpha 0.8 → 0.7 → 0, normal | flat, facingTilt x 90 |
| Smoke | smoke puff, y 490, burst 8 at 0.25, life 2, speed 60, gravity y −60, size 70 → 180, spin, alpha 0 → 0.35 → 0, normal | thickness 60, jiggleZ 20 |

Time the ground layers to the frame where the baked bolt touches the ground (here about 0.12 s), not to 0. From front, three-quarter and side the bolt is crisp and branched. From straight above it still runs past the ground, because a camera-facing sprite does not shorten; for top-down games keep the bolt short or use a flat flash and ring only.

Particle-only bolts were tried and rejected: particles placed on a bolt mask read as a dotted, glittery line, and a fast particle with a ribbon trail records only a point or two per simulation step, so it draws a straight tapered smear, not a jagged bolt.

## 3D Mesh recipes

These use `depth.mesh` (see the skill's 3D Mesh section). "mesh" lists the mesh settings; layers without a facing stand on the floor. Ground line y 520.

### Shield dome (mesh, loop)

| Layer | Setup | Depth |
| --- | --- | --- |
| Hex dome | Hex, y 520, burst 1, life 3.2, size 400, cyan alpha 0 → 0.9 → 0.9 → 0.9 → 0.9, additive | mesh dome, tiling 8 × 2, scroll v 0.06, rim 0.85 |
| Energy dome | Noise, y 520, burst 1, life 3.2, size 404, blue alpha 0 → 0.6 → 0.6 → 0.6 → 0.6, additive | mesh dome, tiling 3 × 1, scroll u 0.05 v 0.12, rim 0.6 |
| Contact ring | Noise, y 519, rate 1.5, life 1.2, prewarm 2, size 390 → 460, alpha 0.8 → 0, additive | mesh ring, innerRadius 0.85, softV 0.5, tiling 6 × 1, scroll u 0.2 |

The rim keeps the faces you look through faint and the silhouette bright from every camera, and the hex pattern turns with the camera. From straight above the hex tiling pinches at the pole; lower U tiling if the game camera looks down.

### Lightning strike (mesh, one shot)

| Layer | Setup | Depth |
| --- | --- | --- |
| Main bolt | Bolt strip, y 520 (the bolt rises from its foot), bursts of 1 at 0 and 0.14, life 0.5, size 30 → 26, alpha 1 → 1 → 0 (white, lavender, violet), additive | mesh bolt, height 18, jag 0.06, restrike 14 |
| Branch bolts | Bolt strip, y 520, bursts of 2 at 0.02 and 0.16, life 0.35, size 14 → 12, start spin ± 180, alpha 0.9 → 0.8 → 0, additive | mesh bolt, height 30, jag 0.1, restrike 20; facing flat, facingTilt x 70 (leaning out) |
| Impact flash | default dot, y 490, bursts of 1 at 0 and 0.14, life 0.12, size 220 → 260, alpha 0.85 → 0, additive | none |
| Shock ring | Noise, y 519, burst 1 at 0.02, life 0.45, size 60 → 520, alpha 1 → 0.7 → 0, additive | mesh ring, innerRadius 0.8, softV 0.5, dissolve 0.35, tiling 5 × 1 |
| Sparks, Scorch | as in the particle Lightning strike, at 0.02 | as there |

The bolt is a real 3D line: it foreshortens from above, kinks differently on each re-strike and each particle gets its own shape. Its ribbon turns to face the camera along its own axis.

### Pillar of light (mesh, 2.6 s)

| Layer | Setup | Depth |
| --- | --- | --- |
| Outer beam | Streaks, y 520, burst 1, life 2.6, size 170 → 190, gold alpha 0 → 0.85 → 0.85 → 0.85 → 0, additive | mesh cylinder, height 3.2, topRadius 1.25, rim −0.75, softV 0.35, tiling 3 × 1, scroll u 0.05 v 0.7 |
| Core beam | Streaks, y 520, burst 1 at 0.05, life 2.4, size 70 → 80, white-gold alpha 0 → 1 → 1 → 1 → 0, additive | mesh cylinder, height 8, rim −0.6, softV 0.3, tiling 2 × 2, scroll u −0.1 v 1.2 |
| Base glow | default dot, y 519, burst 1, life 2.6, size 360 → 400, gold alpha 0 → 0.7 → 0.7 → 0.7 → 0, additive | flat, facingTilt x 90 |
| Base ring | Noise, y 518, rate 2.5 for 2.2 s, life 0.8, size 160 → 380, alpha 0.7 → 0, additive | mesh ring, innerRadius 0.8, softV 0.5, tiling 5 × 1, scroll u 0.3 |
| Rising motes | default dot, y 510, circle radius 60, rate 40 for 2.2 s, life 1.4, speed 260 ± 120, angle 90 ± 6, size 9 → 3, additive | thickness 110 |

A negative rim gives a soft volumetric beam with no hard edge. A soft camera-facing dot laid flat is a better ground glow than a disc mesh, whose centre has no texture detail.

### Tornado (mesh, loop)

| Layer | Setup | Depth |
| --- | --- | --- |
| Funnel | Streaks, y 520, burst 1, life 3.2, size 120, dust-brown alpha 0 → 0.55 → 0.55 → 0.55 → 0.55, normal | mesh cylinder, height 3.4, topRadius 3, rim −0.7, softV 0.25, tiling 3 × 1, scroll u 0.9 v 0.35 |
| Inner swirl | Noise, y 520, burst 1, life 3.2, size 90, pale sand alpha 0 → 0.4 → 0.4 → 0.4 → 0.4, additive | mesh cylinder, height 4, topRadius 3.2, rim −0.8, softV 0.3, tiling 2 × 2, scroll u 1.4 v 0.5 |
| Spiral band | Streaks, y 520, burst 1, life 3.2, size 150, spin 0 → −900, alpha 0 → 0.45 → 0.45 → 0.45 → 0.45, additive | mesh spiral, height 2.8, topRadius 2.4, turns 3, softU 0.15, softV 0.4, rim −0.4 |
| Ground dust | Noise, y 519, rate 2, life 1.4, prewarm 1.5, size 180 → 420, alpha 0.4 → 0, normal | mesh ring, innerRadius 0.35, softV 0.5, tiling 4 × 1, scroll u 0.6 |

U scroll turns the walls; V scroll lifts them. Add the particle tornado's debris and dust layers around it for life.

### Sword slash (mesh, one shot)

| Layer | Setup | Depth |
| --- | --- | --- |
| Slash arc | Slash band, y 360, burst 1, life 0.4, size 460 → 520, spin 150 → 30, alpha 0.9 → 0.7 → 0 (white, ice blue, blue), additive | mesh arc, sweep 170, innerRadius 0.55, taper 0.85, softU 0.12, dissolve 0.3, scroll u −1.5; facing flat, facingTilt x 25 y −20 |
| Slash core | Slash band, y 360, burst 1 at 0.02, life 0.3, size 450 → 500, spin 140 → 40, alpha 0.8 → 0, additive | mesh arc, sweep 120, innerRadius 0.88, taper 0.9, softU 0.2; same facing |

The arc starts centred on the card's right; spin turns it into place and sweeps it. Seen edge-on a flat slash thins to a line, as in any 3D game; tilt it toward the main camera.

### Ground blast (mesh, one shot)

| Layer | Setup | Depth |
| --- | --- | --- |
| Blast dome | Noise, y 520, burst 1, life 0.7, size 80 → 460, alpha 1 → 0.8 → 0 (cream, orange, red-orange), additive | mesh dome, height 0.7, rim 0.6, dissolve 0.35, tiling 4 × 2, scroll v 0.6 |
| Shock torus | Noise, y 516, burst 1 at 0.04, life 0.6, size 120 → 640, alpha 0.9 → 0, additive | mesh torus, innerRadius 0.86, height 0.5, rim −0.4, tiling 6 × 1, scroll u 0.5 |
| Dust ring | Noise, y 519, burst 1 at 0.06, life 1.1, size 140 → 720, grey-brown alpha 0.6 → 0, normal | mesh ring, innerRadius 0.55, softV 0.5, dissolve 0.5, tiling 5 × 1 |

Dissolve breaks the dome up as it fades instead of leaving a fading glass bowl. Add the ground slam's debris and sparks for a full hit.

## Baking a 2D effect into a 3D sprite

The editor's 2D effect layers (Lightning, Shield, Fire, Energy Beam, Shockwave, 2D mesh effects and the rest) do not show in the 3D view or the 3D players yet; the 3D view says "Not shown in 3D yet". Prefer 3D Mesh shapes; bake when the build has no 3D Mesh or the game uses Pixi 3D. To use one in a 3D effect:

1. Put the 2D effect in a group in the clip, alone and visible, and shape it in 2D (for a dome set the Shield's Aspect to 1; for a strike make the Lightning vertical).
2. Bake it: `slotfx_bake_timeline_preview` without `view3d` (or the group's Bake panel), with `renderSpritesheet: true`, a frame count that fits the sheet (12 frames at 1280 px wide needs `maxSheetSide` 4096), and `uniformGrid: true`.
3. Crop every frame to one square box around the effect (the union of the frames' bounds), scale to 256 px cells, and pack them into a sheet. Import it with `slotfx_import_asset` and `spritesheet: { columns, rows, frameCount }`.
4. Play it on one camera-facing 3D particle with `particle.spriteSheet.tilesX/tilesY/frameCount/fps/loop`, life equal to the frames ÷ fps (shorter to cut a trailing re-strike), and build the 3D parts around it (ground ring, scorch, sparks, smoke) as particles.

## Fire (loop)

| Layer | Setup | Depth |
| --- | --- | --- |
| Flames | flame puff A, Emission Shape cone (radius 38) at y 498, rate 70, life 1.0 ± 0.2, speed 95 ± 20, angle 90 ± 10, gravity y −260, damping 0.6, turbulence 45 (time scale 1.5), size 64 ± 20 → 16, start spin ± 180, end spin 50, ramp ffb85a → ffa040 → ff8226 → e0461a → 8a1c10 → 2a0a08 with alpha 0 → 0.34 → 0.3 → 0.22 → 0.1 → 0, additive, max 200 | jiggleZ 30 |
| Licks | flame puff B, cone (radius 30) at y 490, rate 40, life 0.75 ± 0.15, speed 150 ± 30, angle 90 ± 14, gravity y −320, damping 0.8, turbulence 70 (time scale 2), Face Direction, Stretch With Motion 0.006, size 52 ± 12 → 10, ramp alpha 0 → 0.3 → 0.25 → 0.12 → 0, additive, max 120 | jiggleZ 40 |
| Core | flame puff C, sphere (radius 18) at y 492, rate 30, life 0.45, speed 40, gravity y −160, damping 2, size 48 → 24, start spin ± 180, pale yellow alpha 0 → 0.25 → 0, additive | none |
| Embers | sphere radius 40 at y 460, rate 16, life 1.8, speed 70, gravity y −160, turbulence 70, Face Direction, Stretch With Motion 0.012, size 6 → 2, additive | jiggleZ 70 |
| Smoke | smoke puff, sphere radius 35 at y 350, rate 7, life 3, gravity (20, −60), size 70 → 200, spin, dark alpha 0 → 0.3 → 0, normal | jiggleZ 30 |
| Heat glow | y 450, rate 2, life 1.2, size 300, orange alpha 0 → 0.22 → 0, additive | none |
| Floor light | y 518, rate 2, life 1.2, size 340 → 360, orange alpha 0 → 0.42 → 0, additive | flat, facingTilt x 90 |

The flame shape comes from many soft, spinning, noisy puffs that rise faster as they go up and shrink, so the body tapers into flickering licks; the Licks layer stretches its puffs along their flight for upward streaks with soft edges. Keep body alphas low (about 0.3): the base, where every puff overlaps, otherwise turns into a white blob.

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
