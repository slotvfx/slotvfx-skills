---
name: slot-vfx-3d-particles
description: Create, convert or repair SlotVFX particle effects that play in real 3D (3D particle layers in the editor's 3D view and the Three.js / Pixi 3D players). Covers converting 2D layers, depth and volume, tilt for ground and wall planes, sprite facing (camera, flat, tumble), draw order and additive build-up in depth, checking from several cameras, and the 3D runtime limits. Use with the 2D particle skills, which still decide the look.
---

# 3D particles in SlotVFX

A 3D particle layer is a normal particle layer with **Convert to 3D** on. Its 2D settings (rate, bursts, life, speed, angle, spread, gravity, size, ramps, textures, blend, turbulence) keep driving it, so build the look with [create-vfx](../create-vfx/SKILL.md) and [particle recipes](../slot-vfx-particle-recipes/SKILL.md) as for 2D. This skill covers only what changes in depth. An effect that looks right from the front can still be a flat sheet, a ball or a blown-out white column from any other angle, so a 3D effect is not done until it has been checked from the side.

## When 3D applies

- 3D layers play in the editor's 3D view and in the **Three.js** and **Pixi 3D** players and exports only. 2D runtimes (WebGL2, Pixi, Phaser, Cocos) do not play them and the export does not bake them. For a 2D game, build in 2D, or bake the 3D result to a spritesheet in the editor (3D toolbar, Bake view) and use that sheet in a 2D layer.
- Use 3D when the game camera moves around the effect, or when the effect has to sit in a 3D scene (on a floor, around a character, between objects). A fixed front camera usually gains little from 3D.

## Converting a layer

- Write `particle.emitter3d` as `{ "enabled": true }`, optionally with `depth`. This is the same as the inspector's Convert to 3D. Depth keys are a patch: keys you leave out keep their value, and `null` clears one. `{ "enabled": false }` plays the layer as 2D again and keeps the depth settings.
- On builds before the fix that made this write a linked layer, `{ enabled: true }` alone produced a broken layer (the 3D bake failed with `Cannot destructure property 'distributionCurve'` and the inspector showed "Inspector paused"). If you see that, convert in the inspector instead and report the build.
- Convert every layer of an effect, not just one: a 2D layer in a 3D scene is a flat card at its Z.

## What the conversion does to each shape

Read this before converting a 2D recipe. These defaults are the most common cause of a bad-looking 3D effect.

| 2D setup | Becomes in 3D | Usually needed |
| --- | --- | --- |
| Point emitter with a spread (`angleVariance`) | A cone of directions around the launch angle. 360 is a full sphere. | Fine for bursts, sparks and explosions. |
| Rectangle | A box whose depth is the smaller of its width and height. | A wide, short rectangle (ground-line fire) is a thin sheet: set `depth.thickness` to about the width for a round base. |
| Line | A box with no depth. | Set `thickness` if it should have volume. |
| Circle or ring | A cylinder along depth, as deep as its diameter, so a ring reads as a tube or a ball from the side. | `thickness` 0–10 for a flat disc or ring; about the diameter for a round volume. |
| Orbit emitter (`emitterType` 1) | A sphere shell. | For a flat swirl (portal, vortex), use a ring shape with tangential and radial acceleration (origin at the emitter) and a small `thickness`. |
| Turbulence / Jiggle X and Y | Wobble only in the canvas plane, so the cloud stays a sheet. | Add `depth.jiggleZ` near the X/Y amount. |

## Depth settings (`particle.emitter3d.depth`)

- `tilt {x, y, z}`: turns the emitter, its spawn shape and its radial/tangential forces. `x` 90 lays a disc, ring or swirl flat on the ground; `x` 90 on an upward emitter points it at the viewer. Gravity, wind and Gravity Z stay in world space.
- `thickness`: spawn depth in px for area shapes.
- `gravityZ`, `windZ`, `jiggleZ`: motion along depth, beside the 2D X/Y values.
- `facing`: how each sprite turns.
  - Missing: faces the camera. Use it for light, glows, smoke, fire puffs, embers, motes and sparks (sparks keep Face Direction and velocity stretch, so they still streak along their flight).
  - `"flat"` with `facingTilt {x, y}`: cards in one plane. `facingTilt.x` 90 lays them on the ground. Use for shockwave rings, ground dust rings, scorch and light pools, magic circles and a portal's void disc. Flat cards thin to a line edge-on, which is what makes them read as part of the scene.
  - `"tumble"` with `tumbleSpeed` (default 180°/s) and `tumbleSpeedVariance`: each card spins about its own random axis. Use for debris, shards, coins, confetti and leaves. Give the texture a non-square shape (separate size axes or an oblong texture), or the tumble cannot be seen.
- `ribbonFacing: "flat"` with `ribbonTilt`: lays a Ribbon Trail in a plane instead of facing the camera.
- `softEdges` (px, Three.js): fades sprites where they pass into the game's solid 3D geometry instead of a hard cut line. Use on smoke, fog and ground dust that touch a floor or walls.
- `farDetail` (percent) and `farDistance`: draw fewer particles when the camera is far. Use when many copies play at once.
- Layer `particle.positionZ` (and group Z) moves the emitter toward (+) or away from (−) the viewer.

## Building for depth

- **Give each material a facing.** One layer of light (camera-facing), one of matter (tumble or flat), one on the ground (flat). An effect made only of camera-facing dots reads as a ball of dots from every side.
- **Anchor to the ground.** A flat light pool, scorch or dust ring under the effect (`facing: "flat"`, `facingTilt.x` 90, at the ground line) does more to place an effect in 3D than any amount of volume. A short-lived ground ring at the impact frame reads as a shockwave.
- **Volume from many smaller sprites.** Spread births through `thickness` and `jiggleZ` so the cloud keeps its shape as the camera turns. Big single sprites (a flash, a void disc, a halo) are fine for light but read as flat discs when they are meant to be solid.
- **Additive build-up.** In depth more sprites line up behind each other along the view, so the same additive stack that looked right in 2D can blow out to white, especially from the side. Starting points: lower the peak alpha of the body layers to about 0.5–0.6, keep only a small hot core near white, and use fewer, larger sprites for the body.
- **Draw order is depth, not the layer list.** In 3D the layer order does not decide what covers what. A normal-blend smoke layer born inside an additive fireball can draw over it as a grey blob. Start the smoke after the fire peaks (a later burst), give its ramp an alpha of 0 at birth, or spawn it around the fire rather than inside it.
- **Scale and perspective.** Sprites near the camera get bigger and far ones smaller. Keep the effect's centre near Z 0 unless it should sit in front of or behind something, and check sizes at the distance the game camera will actually use.
- **Light in the scene.** The particles are not lit by the scene. Colour shading (darker cool shadow side, warm lit side) has to come from the ramp and the texture, as in 2D.

## Checking it

- `slotfx_render_preview` and `slotfx_capture_viewport` show the 2D canvas: 3D layers from the front camera only, and a blank or stale image while the editor shows its 3D view (newer builds warn). Use them for timing only.
- To see 3D, use `slotfx_bake_timeline_preview` with `renderSpritesheet: true` and `view3d: { eye, target }` in project pixels (y down, z toward the viewer). Builds whose MCP server dropped `view3d` rendered every camera from the front; if a side view and a front view come back identical, the camera is not being applied.
- Render at least three cameras on the same frame: front; three-quarter from above (for a 1280×720 canvas, eye about `{1200, 120, 620}` looking at the effect); and side, nearly level (eye about `{1500, ycentre, 60}`). Add a view from above for anything on the ground. On a canvas of H px height the front camera stands about `H / (2·tan 22.5°)` ≈ 1.21 × H in front of the canvas.
- Use `uniformGrid: true` so frames keep their order and position. The sheet is transparent: white and pale additive light can vanish on a light image viewer, so judge glows with that in mind (or with `imageOutput: "file"` over a dark background when your client can).
- Check against these failure signs: the side view is a thin line that should be a volume; a disc or ring turns into a ball; the core is a white blob; a grey smoke disc covers the fire; a ground ring stands upright; debris all show the same face.
- For many copies, measure on the target 3D runtime with [performance](../slot-vfx-performance/SKILL.md) before choosing counts, and consider `farDetail`.

## Starting points (tested on a 1280×720 canvas, Three.js bake)

These turned the converted 2D recipes into effects that held up from the side. Tune to the scene.

- **Campfire:** flame and heart rectangles with `thickness` about their width (80 for a 90 px fire) and `jiggleZ` 50–80; body alpha peaks about 0.6; embers `thickness` 90, `jiggleZ` 70; smoke `thickness` 70, `jiggleZ` 40; a flat floor light (`facing: "flat"`, `facingTilt.x` 90, about 300 px, additive, alpha about 0.45) at the ground line.
- **Explosion:** fireball, flash and sparks as camera-facing spheres (360 spread); a flat ground dust ring at the floor (`facingTilt.x` 90) expanding over about 0.35 s; debris tumbling at 420 ± 240°/s with 20×9 px chips; smoke burst at 0.3 s with ramp alpha 0 → 0.4 → 0.
- **Portal (vertical, facing the viewer):** swirl from a ring (inner 150, outer 170) launched inward with tangential acceleration about 900 and radial about −260 (origin at the emitter), Face Direction on, `thickness` 6; rim motes on a ring with `thickness` 8; the void as one `facing: "flat"` card; a soft camera-facing glow behind at low alpha. For a portal on the floor, add `tilt.x` 90 to the ring layers and `facingTilt.x` 90 to the void.
