---
name: slot-vfx-3d-particles
description: Create, convert or repair SlotVFX particle effects that play in real 3D (3D particle layers in the editor's 3D view and the Three.js / Pixi 3D players). Covers converting 2D layers, depth and volume, tilt for ground and wall planes, sprite facing (camera, flat, tumble), 3D Mesh shapes (rings, cylinders, domes, arcs, spirals, bolts, shapes from paths, imported .glb/.gltf/.obj models) with layered materials (scroll, rim, dissolve, noise, gradient map, wipe, twist, wobble), draw order and additive build-up in depth, checking from several cameras, the 3D runtime limits, 3D craft (timing stages, layering, blend roles) and tested recipes (ground slam, magic circle, tornado, coin fountain, shield dome, lightning, fire, pillar of light, sword slash, ground blast, portal, path and model effects). Use with the 2D particle skills, which still decide the look.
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
| Emission shape `sphere` (`emissionRadius`, `emissionSphereFill`) | A real 3D sphere: shell when fill is 0, solid when 1. | Use it for domes, shields, auras and explosions instead of faking a ball with a circle. |
| Emission shape `cone` (`emissionRadius` plus the launch angle and spread) | A 3D cone of births and directions. | Fountains, jets, muzzle bursts. |
| Orbit emitter (`emitterType` 1) | A sphere shell. | For a flat swirl (portal, vortex), use a ring shape with tangential and radial acceleration (origin at the emitter) and a small `thickness`. |
| Turbulence / Jiggle X and Y | Wobble only in the canvas plane, so the cloud stays a sheet. | Add `depth.jiggleZ` near the X/Y amount. |

## Depth settings (`particle.emitter3d.depth`)

- `tilt {x, y, z}`: turns the emitter, its spawn shape, its launch direction and its radial/tangential forces. `x` 90 lays a disc, ring or swirl flat on the ground; `x` 90 on an upward emitter points it at the viewer. Gravity, wind and Gravity Z stay in world space. So for anything that should rise from a ground disc (columns, dust, fire, motes), tilt the disc flat and make it rise with negative world gravity (y up is negative) and little launch speed, not with speed and angle, which the tilt turns toward the viewer.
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
- `mesh`: draws each particle as a built-in 3D shape instead of a flat sprite. See the next section.

## 3D Mesh shapes (`depth.mesh`)

On builds whose `particle.emitter3d` schema lists `depth.mesh`, a 3D layer can draw each particle as a real 3D shape with a VFX material. Use it for anything with a solid 3D form: domes and shields, beams and pillars of light, funnels, shock rings that must foreshorten, slashes, and lightning bolts. Older builds do not have it; use the camera-facing and baked-sheet methods below instead.

- Write it whole: `depth.mesh` is replaced, not merged, so send every mesh setting you want each time. `null` removes it.
- `shape`: `ring`, `disc`, `cylinder`, `cone`, `sphere`, `dome`, `torus`, `arc`, `spiral`, `cross`, `plane`, `bolt`, and on newer builds `lathe`, `sweep`, `extrude` (made from a project path) and `model` (an imported 3D model). Check the schema's shape list.
- The particle's size is the shape's width. `height` is its length along its main axis as a share of the width (a dome of height 1 is a half sphere; a cylinder of height 3 is three times as tall as wide). For `bolt` the size is the bolt's width and `height` its length in widths (about 15–30).
- Without `facing` the shape stands on the floor: cylinders, cones, domes, spirals and bolts rise from the particle, and discs, rings, arcs and tori lie flat. Place ground shapes at the ground line. `facing: "flat"` with `facingTilt` turns the shape (`x` 0 stands a ring upright facing the front camera; tubes then point away from the viewer); `"tumble"` tumbles it. Spin turns it about its axis.
- The layer's texture, colour ramp, size curve and lifetime still apply. Use one particle per shape (a burst of 1), and a few for layered shells.
- Shape settings: `segments` (default 48), `innerRadius` (ring, arc, torus), `topRadius` (cylinder and spiral; above 1 opens a funnel), `sweep` (degrees drawn; arc default 120), `taper` (arc tips), `turns` (spiral), `jag` and `restrike` (bolt kinks and how often the bolt re-strikes).
- Material: `tiling {u, v}` and `scroll {u, v}` (repeats per second; U runs around the shape or along an arc, V up the axis or outward on flat shapes), `rim` (positive glows the edges seen side-on and keeps the faces you look through faint: shields and energy shells; negative fades the edges: soft beams and pillars with no hard silhouette), `softU` / `softV` (fade at the ends: an arc's tips, a pillar's top and bottom, a ring's edges), `dissolve` (as alpha falls the shape breaks up by the texture's brightness instead of fading evenly).
- Layered material (newer builds; check the schema for `noise`, `gradient`, `wipe`, `twist`, `wobble`, `glow`). These are what make a mesh read as energy instead of a textured plastic shape. Optional; use the ones the look needs:
  - `noise {scale {u, v}, scroll {u, v}, mask, distort}`: a second procedural noise panning on its own. `mask` (0–1) breaks the shape into drifting patches; `distort` (about 0.03–0.12) bends the texture so it flows instead of sliding. Scroll the noise in a different direction or speed from the texture: two layers moving apart are what hide the repeat and make a surface feel alive.
  - `gradient`: 2–4 colours, dark to bright. The texture's brightness picks the colour, so faint parts go deep and hot parts go near white. Keep the texture white and the colour ramp white or a light tint, and let the gradient carry the colour. One texture then serves fire, ice, gold and void.
  - `wipe` (0–1, a share of U): a window that sweeps along U over each particle's life, so slashes, arcs, coils and beams draw on and off along their length instead of fading in place.
  - `twist` (turns from bottom to top): scrolling flows in a spiral. Funnels, beams, portals.
  - `wobble {amount, scale, speed}`: the surface moves by noise (amount as a share of the size: 0.01–0.03 for a shield, 0.05–0.08 for smoke and dust walls). Without it big shapes look rigid.
  - `glow` (1–2.5): a brightness multiplier for additive hot parts; use it instead of stacking more layers.
- Path shapes (newer builds): `pathId` names a project path; editing the path reshapes the mesh. `lathe` spins the path around an upright axis through its leftmost point (draw the right half of the outline: chalices, vases, flames, goblets, bells, fountains of light); `sweep` runs a tube of radius `tube` (share of the size, default 0.04) along the path, anchors' depth included (coils, trails around a character, lightning that follows a set route, ribbons); `extrude` pushes a closed outline into a slab `height` thick (stars, runes, logos, emblem shapes). The path's largest extent becomes one size across. A path without curve handles gives visible corners on a sweep; add handles or more points for smooth curves. `wipe` along a sweep makes energy travel the path.
- Models (newer builds): import a `.glb`, a `.gltf` with embedded buffers or an `.obj` as an asset of type `model-3d` (`slotfx_import_asset` with a `data:` URL, or the Assets panel upload), then use `shape: "model"` with `assetId`. It stands on the floor as authored (its up axis up), its largest extent one size across. Its own UVs carry the material, so tiling, scroll, noise, gradient, rim and dissolve all work. Use simple, low-poly shapes (crystals, blades, shards, coins, runes, skulls); keep them well under the 100,000-triangle limit when many particles draw them. A model with no UVs still draws but takes only a flat colour from the texture.
- Textures for meshes should tile. Useful ones: soft tileable noise (energy shells, dust, dissolve), long streaks along V (beams, tornado walls), a hex grid (shields), cells with bright cracked edges (energy membranes, lava, ice, shock rings), caustic ridges (magic and water shells), soft warped wisps (smoke walls, auras, vortices), a strip that is bright in the middle across U (bolts), and a band bright at one V edge with a ragged inner edge and streaks along U (slashes, shock fronts). High contrast textures work best with a gradient map: the darks become the deep colour and only the ridges go hot.
- A mesh layer is drawn in the editor 3D view, the Three.js player and the Pixi 3D player. The 2D front view draws each particle as a flat card. A subemitter's particles draw as flat cards in Pixi 3D (the export warns), so give a shape its own layer.
- Combine meshes with particles: the mesh gives the form, particles give the life (sparks off a bolt, motes rising in a beam, dust around a funnel, a soft camera-facing glow under a ring).

## Building for depth

- **Give each material a facing.** One layer of light (camera-facing), one of matter (tumble or flat), one on the ground (flat). An effect made only of camera-facing dots reads as a ball of dots from every side.
- **Anchor to the ground.** A flat light pool, scorch or dust ring under the effect (`facing: "flat"`, `facingTilt.x` 90, at the ground line) does more to place an effect in 3D than any amount of volume. A short-lived ground ring at the impact frame reads as a shockwave.
- **Spawn above the ground, not on it.** A sprite centred on the ground line pokes below the floor by half its size. Lift ground-born layers by about half their start size, or fade them in from alpha 0 as they rise.
- **Long upright shapes need a mesh.** A camera-facing card always turns to face the viewer, so one tall card (a beam, a light column, a bolt) does not shorten when seen from above and runs past the ground. Use a `cylinder` or `bolt` mesh. Without meshes, build a column from many rising soft sprites spawned on a flat disc.
- **A sphere needs a rim.** A dome or shield of camera-facing dots reads as a fuzzy ball. Use a `dome` or `sphere` mesh with `rim` about 0.6–0.9. Without meshes, add one large camera-facing ring card (a soft ring texture, additive, low alpha) at the sphere's centre: it always outlines the silhouette, from every angle.
- **Volume from many smaller sprites.** Spread births through `thickness`, a `sphere` shape and `jiggleZ` so the cloud keeps its shape as the camera turns. Big single sprites (a flash, a void disc, a halo) are fine for light but read as flat discs when they are meant to be solid.
- **Orbits that hold their radius.** With tangential acceleration `a` and damping `d`, particles settle at a speed of about `a / d`. To keep them on a circle of radius `r`, radial acceleration must be about `−speed² / r` (origin at the emitter). Weaker pull gives a widening funnel (good for a tornado top), stronger pull collapses the ring.
- **No hard-edged flame shapes.** A teardrop or tongue texture turned along its flight reads as a field of triangles in 3D. Build fire from soft noisy puffs with random spin that shrink as they rise, and stretch a few of them along their flight for licks.
- **2D effect layers are not in 3D yet.** Lightning, Shield, Fire, Energy Beam, Shockwave, 2D mesh effects and the other effect layers do not draw in the 3D view or the 3D players. Prefer 3D Mesh shapes. When a build has no 3D Mesh, or the game uses Pixi 3D, bake the 2D effect into a spritesheet and play it on a camera-facing 3D particle (steps in [references/3d-recipes.md](references/3d-recipes.md)). This is right for anything round and from side-on cameras; seen from above a tall sheet still does not shorten.
- **Particle bolts do not work.** Particles on a bolt mask read as glitter, and a ribbon on a fast particle gets one point per simulation step, so it draws a straight smear. Use a `bolt` mesh. Ribbons need slow, long-lived particles to show a shape.
- **Streaks: stretch a round dot.** For sparks and fast debris use the default round soft dot with Stretch With Motion (stretch = 1 + speed × multiplier; useful multipliers are about 0.004–0.02). A texture that is already a streak, stretched again, renders as a beaded dotted line.
- **Thin lines on flat cards shimmer edge-on.** Fine rune lines on a flat magic circle break into dots at low camera angles. Keep line work at least 3–4 px wide on the texture, and add a soft camera-facing glow over the circle so it still reads when seen almost edge-on.
- **Additive build-up.** In depth more sprites line up behind each other along the view, so the same additive stack that looked right in 2D can blow out to white, especially from the side. Starting points: lower the peak alpha of the body layers to about 0.5–0.6, keep only a small hot core near white, and use fewer, larger sprites for the body.
- **Draw order is depth, not the layer list.** In 3D the layer order does not decide what covers what. A normal-blend smoke layer born inside an additive fireball can draw over it as a grey blob. Start the smoke after the fire peaks (a later burst), give its ramp an alpha of 0 at birth, or spawn it around the fire rather than inside it.
- **Colliders act on every layer.** A path collider (`path.collider`, a horizontal line is a floor through all depth) pushes every particle layer in the project, even layers in a hidden group or another effect. Particles born below a floor get stuck under it. Keep floors only in projects or clips that need them, and spawn above them.
- **Scale and perspective.** Sprites near the camera get bigger and far ones smaller. Keep the effect's centre near Z 0 unless it should sit in front of or behind something, and check sizes at the distance the game camera will actually use.
- **Light in the scene.** The particles are not lit by the scene. Colour shading (darker cool shadow side, warm lit side) has to come from the ramp and the texture, as in 2D.

## Craft that makes 3D effects read well

These are optional techniques that can help; pick the ones that fit the effect.

- **Stages in time.** Anticipation, then the hit, then the aftermath. A telegraph (glow, charge-up, ground marking) starts at least 0.25 s before the hit, and about 0.65 s if the player has to react to it. Put a short contact flash on the impact frame itself.
- **Fast then slow.** Debris and sparks start fast and slow down quickly (damping or drag); smoke and dust arrive a little later and move slower and longer. The contrast is what sells the force.
- **Variation in threes.** Mix about three sizes, three speeds and three rhythms (a big slow layer, a medium layer, many small quick ones). One size of everything reads as a texture, not as an event.
- **One job per layer.** Build from layered single-purpose emitters (flash, core, sparks, debris, smoke, ground ring, lingering motes) rather than one emitter doing everything. Each can then get its own facing, blend and timing.
- **Blend by material.** Additive for light (flash, fire, glow, sparks, magic); normal blend for matter (smoke, dust, rocks, coins). Normal-blend smoke over additive light also gives the effect a darker edge to read against.
- **Smoke that does not repeat.** A single soft billowy puff texture with a slow random spin (about ±20–40°/s), growing and fading, reads better than an eroding flipbook in 3D, where flipbook frames turn into visible balls.
- **Readable silhouette.** Check the shape at the size the game shows it. If the effect is a blob at game distance, push contrast between core and edges and cut layers that only add haze.
- **Check every angle and distance.** Front, three-quarter, side and top, close and far. A 3D effect is judged from the worst angle the game allows.
- **Mesh pole pinch.** A texture tiled several times around a dome or sphere pinches into a star at the top pole, which shows from above. Keep U tiling low (1–3) on domes seen from above, or use a pattern that hides it.
- **Textures.** Drawing textures procedurally (soft puff, ring, rock chip, glint, coin, rune circle, tileable noise, streaks, hex grid) and importing them works well. Keep them white or neutral and colour them with ramps, so one texture serves many effects.

## Checking it

- `slotfx_render_preview` and `slotfx_capture_viewport` show the 2D canvas: 3D layers from the front camera only, and a blank or stale image while the editor shows its 3D view (newer builds warn). Use them for timing only.
- To see 3D, use `slotfx_bake_timeline_preview` with `renderSpritesheet: true` and `view3d: { eye, target }` in project pixels (y down, z toward the viewer). Builds whose MCP server dropped `view3d` rendered every camera from the front; if a side view and a front view come back identical, the camera is not being applied.
- Render at least three cameras on the same frame: front; three-quarter from above (for a 1280×720 canvas, eye about `{1200, 120, 620}` looking at the effect); and side, nearly level (eye about `{1500, ycentre, 60}`). Add a view from above for anything on the ground. On a canvas of H px height the front camera stands about `H / (2·tan 22.5°)` ≈ 1.21 × H in front of the canvas.
- Use `uniformGrid: true` so frames keep their order and position. The sheet is transparent: white and pale additive light can vanish on a light image viewer, so judge glows with that in mind (or with `imageOutput: "file"` over a dark background when your client can).
- Check against these failure signs: the side view is a thin line that should be a volume; a disc or ring turns into a ball; the core is a white blob; a grey smoke disc covers the fire; a ground ring stands upright; debris all show the same face; a beam or bolt runs past the ground in the top view; flames show straight edges or triangles; a bolt looks dotted; sprites poke below the floor; orbiting particles drift outward.
- For many copies, measure on the target 3D runtime with [performance](../slot-vfx-performance/SKILL.md) before choosing counts, and consider `farDetail`.

## Tested recipes

[references/3d-recipes.md](references/3d-recipes.md) has full layer settings, tested from four cameras, for a ground slam, a magic circle summon, a dust tornado, a coin fountain, a shield dome, a lightning strike and a fire, 3D Mesh versions of the shield dome, lightning strike and tornado plus a pillar of light, a sword slash, a ground blast and a portal (all on the layered material), path-shape effects (a lathed chalice, a swept energy coil, an extruded star) and imported-model effects (a crystal burst and a spectral sword), and a campfire, an explosion and a portal, with the textures each uses and a speed check. Read the closest one before building, and adapt it rather than starting from zero.
