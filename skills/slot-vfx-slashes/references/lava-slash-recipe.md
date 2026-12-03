# Lava slash recipe: burning arc with smoke

**Status: approved by the user.** Built in December 2026 with SlotVFX MCP 0.9.88 on the same Spine sword attack as the [weapon slash recipe](weapon-slash-recipe.md) (Esoteric's public Hero sample, `attack` animation). It is the second approved weapon-swing style. Use it when the user asks for a fire, lava, flame or burning slash. For a clean energy slash, start from the blue comet ring instead.

It reuses the comet ring's swing fit and timing, and adds the four-part anatomy from the video below: a dark smoky base, a bright flame highlight that burns away, embers as support, and a hit flare that matches the slash.

What the approved result looks like over time:

| Time | What shows |
|---|---|
| Swing start + 0.03 s | Orange and yellow flame forms beside the blade, with a little dark red smoke at the tail. |
| Mid swing | The flame grows with the blade. It is widest and brightest at the head. The tail is already broken into loose tongues. Embers drop along the swing. |
| Contact | The head flashes white-hot for 1 to 2 frames. A white star with a long spike along the blade fires at the tip, and flame spikes are thrown out and back. |
| Contact + 0.04 to 0.1 s | The flame burns away from the tail toward the head. Its broken edges cool to dark red. Embers burst from the tip. |
| Contact + 0.13 s | The flame is gone. Streaks of dark red smoke remain where the arc was and wear away by about contact + 0.22 s. |
| Contact + 0.25 to 0.5 s | Only embers remain. They drift slightly upward and fade. |

## The anatomy behind it

From [Anatomy Of A Slash](https://www.youtube.com/watch?v=QyI8ZS-G9nw) by onetupthree, studied frame by frame with its captions. Paraphrased; no media is included.

1. **Base.** The main shape. A ring with straight UVs and a tapering texture. It moves by UV offset or flipbook. It goes away by follow-through, opacity, erosion or flipbook.
2. **Highlight.** Same motion as the base, but a smaller area with much more visual weight: brighter, or a contrasting colour. Its shape reflects the weapon. A dagger gets a thin ripping highlight; a longsword gets an aggressive taper.
3. **Support.** Wind and specks. These may leave the slash bounds but must never outshine the highlight.
4. **Impact.** It matches the slash (reuse the same specks), follows the weapon's lore, has one long thin element, and moves in a direction: specks fly back, and a thin diamond runs along the tangent.

Know the weapon's lore before picking colours and shapes. A lava blade burns and smokes; an ice blade is sharp and layered.

Measured on the video at 30 fps: its slashes form in about 3 frames. The erosion example breaks into concentric streaks from the tail and lasts about 11 frames (about 0.33 s). In the lava example, the highlight erodes from tail to head in about 6 frames, and dark smoke lingers after it.

The video's lava breakdown:
- **Base:** dark red, erosion.
- **Highlight:** bright orange to yellow, distortion, loose scattered parts.
- **Support:** small embers, light on the sword, dark trailing smoke.
- **Impact:** a lava cone out and back, specks going back and to the side.

## Layers

| Layer | Construction | Order | Notes |
|---|---|---|---|
| Lava arc | `shaderEffect` with the arc shader below | Behind the character | Square quad centred on the swing pivot. Smoke base and flame highlight in one shader. |
| Hit flare | `shaderEffect` with the flare shader below | In front | 460 px quad centred on the blade tip at contact |
| Tip embers | One particle burst at the tip | In front | Values below |
| Swing embers | Small bursts from an emitter keyed along the head | In front | Values and keys below |

Build steps are the same as the [weapon slash recipe](weapon-slash-recipe.md#build-steps-verified-in-this-build): measure the swing, create each `shaderEffect`, create its graph, wire `uv`, `tm` and a `custom/expression` node, and probe the clock. A `custom/expression` node added by patch needs `value: {color1: [r, g, b], color2: [r, g, b]}`. Set its code afterwards with `slotfx_set_shader_node_param` (param `code`).

**Keep it beside an approved slash, not on top of it.** Put the lava layers in their own clip (`slotfx_create_timeline` with `includedLayerIds`: the Spine plus the four lava layers) and keep them out of the clip that plays the approved slash. Write the ember keys on the lava clip with `timelineId`. Read both clips' `includedLayerIds` back afterwards: in this build, deleting a layer's keys on the active clip added that layer back to the clip.

## Lava arc shader

Fit the first block to your measurements, as for the comet ring. The swing values below are the Hero's.

```glsl
// Lava slash arc (SlotVFX custom/expression). Quad centred on the swing pivot.
// Anatomy: dark red smoke base, bright flame highlight broken into loose tongues,
// erosion (threshold) dissipation from the tail, smoke lingers after the flame.
// ---- Fit block (same swing fit as the comet slash) ----
float CLIP = 2.0;      // clip length in s; p_time was the clip phase in this build (probe it)
float QUAD = 900.0;    // vfxEffect.shaderWidth = shaderHeight
float SQUASH = 0.92;   // ring height / width
float R_OUT = 388.0;   // outer edge: blade-tip radius + 5-10 px
float W_MAX = 250.0;   // thickness at the head
float A_TAIL = -130.0; // tail end, degrees (0 = right, +90 = down)
float A_FROM = -95.0;  // head angle when the swing starts
float A_TO = 20.0;     // head angle at contact
float T_SWING = 0.10;  // swing start, s
float T_HIT = 0.21;    // contact, s
float T_BURN0 = 0.225; // flame starts burning away at the tail
float T_BURN1 = 0.40;  // flame gone at the head
float T_SMOKE1 = 0.68; // smoke gone
float HI0 = 0.45;      // flame share of the width at the tail
float HI1 = 0.88;      // flame share of the width at the head
vec3 cSmoke = vec3(0.30, 0.05, 0.04);
vec3 cEmber = vec3(0.62, 0.07, 0.02);
vec3 cOrange = vec3(1.0, 0.40, 0.05);
vec3 cYellow = vec3(1.0, 0.78, 0.22);
vec3 cHot = vec3(1.0, 0.97, 0.86);
vec3 cGlow = vec3(1.0, 0.45, 0.10);
// ---- Body ----
float t = p_time * CLIP;
vec2 p = (p_uv - 0.5) * QUAD;
vec2 q = vec2(p.x, p.y / SQUASH);
float r = length(q);
float ang = degrees(atan(q.y, q.x));
float sh = clamp((t - T_SWING) / (T_HIT - T_SWING), 0.0, 1.0);
float hA = A_FROM + (A_TO - A_FROM) * (1.0 - pow(1.0 - sh, 2.2));
float u = (ang - A_TAIL) / max(hA - A_TAIL, 1.0);
float uc = clamp(u, 0.0, 1.0);
float uA = (ang - A_TAIL) / (A_TO - A_TAIL);
float on = step(T_SWING + 0.01, t) * (1.0 - step(T_SMOKE1, t));
float wob = (noise(vec2(uA * 7.0, t * 6.0)) - 0.5) * 16.0 * smoothstep(0.2, 0.8, uc);
float rr = r + wob;
float width = max(W_MAX * pow(uc, 0.6), 0.5);
float x = (R_OUT - rr) / width;
float xc = clamp(x, 0.0, 1.0);
float uEnd = 1.0 - 0.10 * xc * xc;
float body = smoothstep(-1.5, 1.5, R_OUT - rr) * (1.0 - smoothstep(0.92, 1.0, x)) * step(0.0, x) * step(0.0, u) * (1.0 - smoothstep(uEnd - 0.006, uEnd, u)) * on;
float s1 = noise(vec2(x * 8.0, uA * 2.2 + 3.0));
float s2 = noise(vec2(x * 19.0 + 7.0, uA * 4.5));
float st = 0.62 * s1 + 0.38 * s2;
float sAge = clamp((t - (T_HIT + 0.03 + 0.12 * uc)) / (T_SMOKE1 - T_HIT - 0.15), 0.0, 1.0);
float sDen = 0.75 * st + 0.3 * smoothstep(0.0, 0.6, uc);
float sCut = mix(0.3, 1.05, sAge);
float sCov = smoothstep(sCut, sCut + 0.12, sDen);
float aS = body * sCov * mix(0.3, 0.68, smoothstep(0.05, 0.5, u)) * (1.0 - 0.3 * sAge);
float xh = x / mix(HI0, HI1, uc);
float hBand = 1.0 - smoothstep(0.75, 1.05, xh + (st - 0.5) * 0.5);
float fAge = clamp((t - (T_BURN0 + 0.08 * uc)) / (T_BURN1 - T_BURN0 - 0.08), 0.0, 1.0);
float fDen = 0.55 * st + 0.3 * (1.0 - clamp(xh, 0.0, 1.0)) + 0.3 * pow(uc, 1.2);
float fCut = 0.27 + 0.22 * (1.0 - uc) + 0.85 * fAge;
float fCov = smoothstep(fCut, fCut + 0.06, fDen);
float aF = body * hBand * fCov;
float heat = fDen - fCut;
float fl = smoothstep(T_HIT - 0.027, T_HIT - 0.015, t) * (1.0 - smoothstep(T_HIT + 0.005, T_HIT + 0.035, t));
heat += 0.25 * fl + 0.06 * (1.0 - smoothstep(T_HIT, T_HIT + 0.08, t)) * uc;
vec3 cF = mix(cEmber, cOrange, smoothstep(0.0, 0.06, heat));
cF = mix(cF, cYellow, smoothstep(0.16, 0.24, heat));
cF = mix(cF, cHot, smoothstep(0.36, 0.46, heat));
float g = exp(-abs(r - R_OUT + 12.0) / 26.0) * smoothstep(0.3, 1.0, uc) * step(0.0, u) * (1.0 - smoothstep(1.0, 1.05, u));
g *= (0.55 + 0.45 * fl) * (1.0 - smoothstep(T_HIT, T_BURN1, t)) * on * 0.7;
float A1 = aF + aS * (1.0 - aF);
vec3 C1 = (cF * aF + cSmoke * aS * (1.0 - aF)) / max(A1, 0.001);
float A = A1 + g * (1.0 - A1);
vec3 C = (C1 * A1 + cGlow * g * (1.0 - A1)) / max(A, 0.001);
out_color = C * p_intensity;
out_alpha = clamp(A, 0.0, 1.0);
```

How it works and what to tune:

- **One streak field drives everything.** `st` is two noise octaves stretched along the arc. It uses `uA`, the angle measured on the finished arc, so the streaks stay in place while the head grows. Using the growing window's `u` instead makes the texture slide.
- **Smoke base.** Dark red, alpha 0.3 at the tail to 0.68 toward the head. Its own erosion (`sCut`) starts after contact, later toward the head, and wears the smoke into streaks. On a dark background it was gone by about contact + 0.22 s; `T_SMOKE1` is only the hard cut-off. A flat, solid maroon base looked heavy.
- **Flame highlight.** It fills the outer part of the width: 45% at the tail, rising to 88% at the head. The streak field breaks its inner edge into tongues. A thin flame band read as a stripe. Its erosion threshold (`fCut`) is already higher at the tail, so the tail is loose and scattered even at peak. After `T_BURN0` the threshold rises, later toward the head (`0.08 * uc`), so the flame burns away from tail to head and is gone by about contact + 0.13 s.
- **Heat colour.** Colour comes from how far the density sits above the erosion threshold. Pieces about to vanish are dark red, and solid areas are orange to yellow. This gives the cooling lava edge. Keep white for the contact flash only (`fl` adds 0.25 heat for 1 to 2 frames). With lower thresholds, the whole head went white and lost the lava colour.
- **Distortion.** `wob` boils the radius by up to 8 px with noise, mostly toward the head. Keep it small and noise-based. A sine wave scallops the edge.
- **Glow.** A warm rim along the outer edge, gone by `T_BURN1`.
- **Other elements.** Swap the six colours and keep the structure. That has not been tested for other styles.

## Hit flare shader

Place the 460 px quad on the blade tip at contact; for the Hero that was (1332, 728). `CONE` points the flame spikes between the outward direction (the blade angle) and backward along the swing. For this clockwise swing that was −30°.

```glsl
// Lava hit flare at the blade tip (SlotVFX custom/expression). Quad centred on the tip at contact.
// White star, a cone of flame spikes thrown out and back against the swing, warm light.
// ---- Fit block ----
float CLIP = 2.0;      // clip length in s (same clock as the arc)
float QUAD = 460.0;    // vfxEffect.shaderWidth = shaderHeight
float T_HIT = 0.21;    // contact, s (same as the arc)
float BLADE = 20.0;    // blade direction at contact, degrees (0 = right, +90 = down)
float CONE = -30.0;    // centre of the flame-spike cone, degrees
float SPREAD = 55.0;   // half-width of the cone, degrees
// ---- Body ----
float t = p_time * CLIP;
vec2 d = (p_uv - 0.5) * QUAD;
float rr = length(d);
float k = smoothstep(T_HIT - 0.025, T_HIT - 0.01, t) * (1.0 - smoothstep(T_HIT + 0.03, T_HIT + 0.12, t));
float ks = smoothstep(T_HIT - 0.02, T_HIT - 0.005, t) * (1.0 - smoothstep(T_HIT + 0.06, T_HIT + 0.16, t));
float e = smoothstep(T_HIT - 0.015, T_HIT + 0.12, t);
float th = radians(BLADE);
vec2 ax = vec2(cos(th), sin(th));
vec2 ay = vec2(-ax.y, ax.x);
float s = dot(d, ax);
float c = dot(d, ay);
float L1 = mix(95.0, 135.0, e);
float sp1 = max(0.0, 1.0 - abs(s) / L1);
float f1 = (1.0 - smoothstep(0.0, 9.0 * pow(sp1, 1.3) + 0.8, abs(c))) * smoothstep(0.0, 0.5, sp1);
float L2 = mix(70.0, 50.0, e);
float sp2 = max(0.0, 1.0 - abs(c) / L2);
float f2 = (1.0 - smoothstep(0.0, 7.0 * pow(sp2, 1.3) + 0.8, abs(s))) * smoothstep(0.0, 0.5, sp2);
float star = max(f1, f2) * (1.0 - smoothstep(0.35, 0.8, e));
float core = 1.0 - smoothstep(5.0, 26.0 * (1.0 - 0.5 * e), rr);
float a = degrees(atan(d.y, d.x));
float da = mod(a - CONE + 180.0, 360.0) - 180.0;
float N = 6.0;
float sec = (da + SPREAD) / (2.0 * SPREAD) * N;
float id = floor(sec);
float inside = step(0.0, sec) * step(sec, N);
float fr = sec - id - 0.5;
float jit = (hash(id * 3.1 + 1.0) - 0.5) * 0.4;
float Ls = mix(95.0, 205.0, hash(id * 5.7 + 2.0)) * (0.3 + 0.7 * smoothstep(0.0, 0.3, e));
float sAl = rr / Ls;
float pd = abs(fr - jit) * radians(2.0 * SPREAD / N) * rr;
float hw = mix(13.0, 22.0, hash(id * 9.1 + 4.0)) * pow(max(1.0 - sAl, 0.0), 0.9) * (1.0 - 0.55 * e);
float spike = inside * step(sAl, 1.0) * (1.0 - smoothstep(hw * 0.6, hw, pd)) * smoothstep(0.05, 0.2, sAl);
float halo = exp(-rr / 70.0) * 0.45;
float aW = clamp(max(star, core), 0.0, 1.0) * k;
float aSp = clamp(spike, 0.0, 1.0) * ks;
vec3 cSp = mix(vec3(1.0, 0.93, 0.62), vec3(1.0, 0.42, 0.06), smoothstep(0.15, 0.85, sAl));
float aH = halo * ks;
float A1 = aW + aSp * (1.0 - aW);
vec3 C1 = (vec3(1.0, 0.98, 0.9) * aW + cSp * aSp * (1.0 - aW)) / max(A1, 0.001);
float A = A1 + aH * (1.0 - A1);
vec3 C = (C1 * A1 + vec3(1.0, 0.5, 0.12) * aH * (1.0 - A1)) / max(A, 0.001);
out_color = C * p_intensity;
out_alpha = clamp(A, 0.0, 1.0);
```

The long streak along the blade is the impact's "long thin element". Six flame spikes of unequal length shoot out within about 0.04 s of contact, then thin and fade by about contact + 0.15 s. The white star lasts about 0.07 s. In the first version the spikes were too small to read at game size.

## Tip embers

| Setting | Value |
|---|---|
| `emissionBursts` | `[{count: 26, time: T_HIT − 0.01}]`, `emissionRate` 0. In renders the burst showed from about contact + 0.01 s. |
| `sourcePosition` | The blade tip at contact; `emissionShape` circle, `emissionRadius` 20 |
| `angle` / `angleVariance` | 90 / 180 |
| `speed` / `speedVariance` | 340 / 200 |
| `damping`, `gravity` | 2.6, `{x: 0, y: −60}` (embers rise a little) |
| `lifeSpan` / `lifeSpanVariance` | 0.55 / 0.25 |
| `startSize` / `startSizeVariance` / `endSize` | 18 / 8 / 0 |
| `blendMode`, `simulationSpace` | `add_soft`, 1 (world) |
| `colorRamp` | (255, 250, 225) a1 → (255, 175, 60) a1 at 0.3 → (235, 80, 20) a0.9 at 0.65 → (140, 25, 10) a0 |
| `stretchVelocityGuided` | false |

## Swing embers

Embers dropped along the swing. They are not attached to the head, so they stay where they were born.

| Setting | Value |
|---|---|
| `emissionBursts` | 5 at 0.125, 5 at 0.14, 5 at 0.155, 5 at 0.17, 4 at 0.185, 4 at 0.2 (every 0.015 s from swing start + 0.025 to contact − 0.01) |
| `emissionShape`, `emissionRadius` | circle, 45 |
| `speed` / `speedVariance` | 110 / 80 |
| `damping`, `gravity` | 1.8, `{x: 0, y: −70}` |
| `lifeSpan` / `lifeSpanVariance` | 0.6 / 0.3 |
| `startSize` / `startSizeVariance` / `endSize` | 15 / 6 / 0 |
| `blendMode`, `simulationSpace` | `add_soft`, 1 (world), so released embers stay where they were born while the emitter moves on. |
| `colorRamp` | (255, 245, 210) a1 → (255, 170, 55) a1 at 0.3 → (230, 75, 20) a0.85 at 0.65 → (130, 22, 10) a0 |

Key `sourcePosition.x` and `sourcePosition.y` as separate tracks (an `{x, y}` value is rejected), linear, `timeMode: "exact"`. Place each key on the head inside the flame band, using the arc's own head angle so births sit on the stroke:

```text
hA(t)  = A_FROM + (A_TO − A_FROM) · (1 − (1 − (t − T_SWING) / (T_HIT − T_SWING))^2.2)
key(t) = pivot + (R · cos hA, SQUASH · R · sin hA),  R = R_OUT − 70
```

Hero keys (t → x, y): 0.11 → (1102, 360), 0.125 → (1234, 432), 0.14 → (1304, 528), 0.155 → (1327, 614), 0.17 → (1325, 679), 0.185 → (1316, 719), 0.2 → (1310, 737).

Embers smaller than about 12 px disappeared at game size.

## Rejected on the way (don't repeat)

- **A thin flame stripe on the outer edge.** Widen the flame toward the head.
- **A flat, solid maroon smoke base.** It looked heavy. Use streaky, eroding smoke at partial alpha.
- **A white head for the whole swing.** It lost the lava colour. Keep white for the contact flash.
- **Weak or short smoke.** The smoke should outlast the flame by about 0.1 s, as in the video.
- **Small spikes and embers.** They vanished at game size.

## Ice and dagger variants (untested)

The same video breaks down two more styles. They have not been built in SlotVFX:

- **Ice:** a muted blue base with no taper. The highlight is bright blue and white, with sharp shapes, several layers, erosion and a large area. Support is wide wind, snow and white smoke. The impact has orbiting snow, blizzard curves that mirror the slash, and a quick pulsing flare.
- **Dagger:** the base matches the weapon's colours and uses follow-through. The highlight is small and bright green. There is no support layer. The impact uses very long, thin crystal shapes with extreme stretch.

## Acceptance

1. Render the lava clip at swing start + 0.03 s, mid swing, contact, contact + 0.04, + 0.09, + 0.19 and + 0.3 s on a representative background.
2. Confirm the flame head sits on the blade, and that nothing moves after contact.
3. Confirm the flame burns away from the tail toward the head, leaving smoke streaks, rather than only dimming.
4. Confirm the white is only at contact, and the arc reads as orange and red, not white.
5. Confirm the ember counts with `liveParticlesByEmitter`, and that swing embers are born along the arc.
6. Confirm the approved slash's clip still plays only its own layers.
7. Ask the user to play it once at normal speed. A good strip does not prove the motion.
