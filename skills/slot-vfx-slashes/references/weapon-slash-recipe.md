# Weapon slash recipe: painted comet ring

**Status: approved by the user.** Built for a sword attack on a Spine character (Esoteric's public Hero sample, `attack` animation, `weapon/sword` skin) with SlotVFX MCP 0.9.88 in December 2026. The user called it good, though not as rich as the hand-painted tutorial below. Earlier versions of the same slash made with particle ribbons, multi-strand trails and a sliding arc were rejected as ugly. Use this as the default starting point for a weapon swing on a 2D character unless the user supplies another style or reference. For a fire or lava style, use the approved [lava slash recipe](lava-slash-recipe.md).

What the approved result looks like over time:

| Time | What shows |
|---|---|
| Swing start + 0.02 s | A short sliver of ring appears beside the blade. |
| Mid swing | The ring grows with the blade. Its head is wide and light blue, and its tail is thin and indigo. |
| Contact | The ring is at full size. For 1 to 2 frames the head flashes near white, and a glint fires at the blade tip. |
| Contact + 0.07 s | The flash is gone and the ring is unchanged in place. Sparks fly from the tip. |
| Contact + 0.2 s | The ring is half as thick, the tail has worn away toward the head, and it is faint. Embers remain. |

## Why it reads

These principles come from a Spine slash tutorial the user supplied: [Spine 2D Tutorial: How to make Weapon Slash Effect](https://www.youtube.com/watch?v=8pKR9drPfQ0). The points are paraphrased from its frames and captions; no media is included.

1. **One painted ring, not lines.** The head sits on the weapon and is the brightest and widest part. The tail is the darkest and thinnest. Brightness runs as a gradient along the arc, and the stroke marks inside it run along the arc and converge on the head. An extra bright top layer adds light.
2. **Match the weapon.** The ring's pivot, radius and head position come from the real blade path. A parent bone places and scales the slash, and a child bone only rotates it.
3. **Keep it fast.** The whole slash lasts about 7 to 10 frames. It forms with the swing, flashes for a frame at contact, holds at its peak for 2 to 3 frames, then fades where it is. Embers may outlive it.
4. **Light sells the edge.** A glint on the blade or tip at contact makes the cut feel sharp. Impact flares and sparks are added last.

Moving, rotating, growing or pulling the arc back after contact looks like slow motion. Once the hit lands, the ring must stay in place: it thins, wears away from the tail and fades.

## Measure the swing first

1. Read the attack's length with `slotfx_get_spine_animation`.
2. Render the Spine layer alone (`slotfx_render_layout` with `entityIds: ["spine:<id>"]`) at 6 to 8 times across the swing. Note the blade tip and hilt in each frame.
3. The **pivot** is the centre of the circle through the tip positions, often near the shoulder. The **tip radius** is the tip's distance from it.
4. Note the tip angle at each time in screen degrees. 0 points right and +90 points down, because y grows downward.
5. Note the **swing start** (the tip starts moving fast) and **contact** (the tip reaches the end of the cut).

Hero example: the pivot is at (1010, 640) and the tip radius is 360 to 385 px. The tip angle is about −84° at 0.11 s, −24° at 0.14 s, +8° at 0.18 s and +19° at 0.21 s. Contact is at about 0.21 s, and the attack lasts 0.4 s.

## Layers

| Layer | Construction | Order | Notes |
|---|---|---|---|
| Arc | `shaderEffect` with the arc shader below | Behind the character | Square quad centred on the pivot |
| Tip glint | `shaderEffect` with the glint shader below | In front | 420 px quad centred on the blade tip at contact |
| Contact sparks | One particle burst at the tip | In front | Values below |

Hide or delete earlier ribbon or trail attempts so they don't show under the new arc.

## Build steps (verified in this build)

1. Create the effect with `slotfx_create_entity`, using `entityType: "vfxEffect"` and `effectType: "shaderEffect"`. Set `vfxEffect.positionX/Y` to the pivot (it is the quad's centre). Set `vfxEffect.shaderWidth` and `shaderHeight` to about 2 × (tip radius + 60); this example uses 900.
2. Call `slotfx_create_shader_graph` with the `effectId`. It creates an `output/material` node whose id varies between graphs (`node_1`, `node_2`, …), so read the graph and use the id it reports.
3. Use `slotfx_apply_shader_graph_patch` to add nodes `uv` (`input/uv`), `tm` (`input/time`) and `expr` (`custom/expression`) with the code. Connect `uv.uv → expr.uv`, `tm.time → expr.time`, `expr.color → <output>.color` and `expr.alpha → <output>.alpha`. Colour params on the node are RGB arrays such as `[1, 1, 1]`; a single number is rejected.
4. **Probe the clock.** With `input/time` wired, `p_time` was the clip's phase from 0 to 1 over a 2 s clip, so seconds = `p_time × 2`. `p_uv` x points right and y points down. Check both again whenever the clip length changes, and set `CLIP` to match.
5. Order the layers with `slotfx_reorder_layers`, front to back: glint, sparks, Spine, arc.
6. Set the Spine `loop` to false. Leave playback looping off for the user's review, so the attack plays once.
7. Render strips with `slotfx_render_layout` on a representative background. A strip takes at most 8 times.

## Arc shader

Fit the values in the first block to your measurements and leave the body alone.

```glsl
// Painted comet slash arc (SlotVFX custom/expression). Quad centred on the swing pivot.
// ---- Fit block: measure these from the weapon animation ----
float CLIP = 2.0;      // clip length in s; p_time was the clip phase in this build (probe it)
float QUAD = 900.0;    // vfxEffect.shaderWidth = shaderHeight
float SQUASH = 0.92;   // ring height / width
float R_OUT = 388.0;   // outer edge: blade-tip radius + 5-10 px
float W_MAX = 245.0;   // thickness at the head: about 2/3 of the blade length
float A_TAIL = -130.0; // tail end, degrees (0 = right, +90 = down)
float A_FROM = -95.0;  // head angle when the swing starts
float A_TO = 20.0;     // head angle at contact (blade-tip angle)
float T_SWING = 0.10;  // swing start, s
float T_HIT = 0.21;    // contact, s
float T_FADE0 = 0.23;  // fade starts about 1-2 frames after contact
float T_FADE1 = 0.44;  // fade finished
float T_GONE = 0.46;   // last visible moment
vec3 cTail = vec3(0.22, 0.14, 0.66);
vec3 cBody = vec3(0.1, 0.45, 1.0);
vec3 cLight = vec3(0.5, 0.87, 1.0);
vec3 cHead = vec3(0.95, 0.99, 1.0);
vec3 cGlow = vec3(0.4, 0.82, 1.0);
// ---- Body ----
float t = p_time * CLIP;
vec2 p = (p_uv - 0.5) * QUAD;
vec2 q = vec2(p.x, p.y / SQUASH);
float r = length(q);
float ang = degrees(atan(q.y, q.x));
float sh = clamp((t - T_SWING) / (T_HIT - T_SWING), 0.0, 1.0);
float hA = A_FROM + (A_TO - A_FROM) * (1.0 - pow(1.0 - sh, 2.2));
float u = (ang - A_TAIL) / max(hA - A_TAIL, 1.0);
float fadeT = smoothstep(T_FADE0, T_FADE1, t);
float vis = step(T_SWING + 0.01, t) * (1.0 - smoothstep(T_GONE - 0.06, T_GONE, t));
float fl = smoothstep(T_HIT - 0.027, T_HIT - 0.015, t) * (1.0 - smoothstep(T_HIT + 0.005, T_HIT + 0.035, t));
float uc = clamp(u, 0.0, 1.0);
float W = W_MAX * mix(1.0, 0.5, fadeT);
float width = max(W * pow(uc, 0.65), 0.5);
float x = (R_OUT - r) / width;
float xc = clamp(x, 0.0, 1.0);
float uEnd = 1.0 - 0.09 * xc * xc;
float tailCut = 0.45 * fadeT;
float outerAA = smoothstep(-1.5, 1.5, R_OUT - r);
float innerAA = 1.0 - smoothstep(0.94, 1.0, x);
float along = smoothstep(tailCut, tailCut + 0.15, u) * (1.0 - smoothstep(uEnd - 0.006, uEnd, u));
float shape = outerAA * innerAA * step(0.0, x) * along * vis;
float n1 = noise(vec2(x * 7.0, u * 1.3 + 2.0));
float n2 = noise(vec2(x * 15.0 + 5.0, u * 2.2));
float V = 0.78 * pow(uc, 1.1) + 0.42 * (1.0 - xc) + (n1 - 0.5) * 0.36 + (n2 - 0.5) * 0.14;
V -= 0.2 * fadeT;
V += 0.22 * (1.0 - smoothstep(T_HIT - 0.01, T_HIT + 0.07, t)) * smoothstep(0.6, 1.0, uc);
V += 0.3 * fl;
vec3 col = cTail;
col = mix(col, cBody, smoothstep(0.24, 0.28, V));
col = mix(col, cLight, smoothstep(0.56, 0.60, V));
col = mix(col, cHead, smoothstep(0.80, 0.84, V));
float a = shape * mix(0.45, 1.0, smoothstep(0.0, 0.45, u)) * mix(1.0, 0.75, smoothstep(0.65, 1.0, x));
a *= 1.0 - 0.8 * fadeT;
float g = exp(-abs(r - R_OUT + 14.0) / 30.0) * smoothstep(0.35, 1.0, uc) * step(0.0, u) * (1.0 - smoothstep(1.0, 1.05, u)) * vis;
g *= (0.6 + 0.4 * fl) * (1.0 - fadeT);
float AT = a + g * (1.0 - a);
vec3 C = (col * a + cGlow * g * (1.0 - a)) / max(AT, 0.001);
out_color = C * p_intensity;
out_alpha = clamp(AT, 0.0, 1.0);
```

Tuning notes:

- **Size.** Set `R_OUT` to the tip radius plus 5 to 10 px, so the head's outer edge rides the tip. Set `W_MAX` to about two thirds of the blade length: the user wanted the slash wide toward the sword.
- **Path.** Put `A_TAIL` 35° to 50° before the swing's starting angle. Fit `A_FROM`, `A_TO`, `T_SWING` and `T_HIT` to the measured tip. The head uses an ease-out (`pow 2.2`), like a fast swing.
- **Colour.** The palette runs indigo tail, blue body, light blue, then a near-white head. Swap the four colours for other elements. For fire or lava, recolouring this ring is not enough: use the [lava slash recipe](lava-slash-recipe.md), which adds smoke and a flame layer that burns away.
- **Fade.** The thickness halves from the inner edge, the tail wears 45% of the way toward the head, and alpha drops to 20%. The colours stay mostly the same. Darkening the whole arc to indigo during the fade looked muddy.
- **Flash.** Adding 0.3 to `V` for about two frames around contact gives the white hit frame.
- **Texture.** Two noise octaves on (`x` across, `u` along), stretched along the arc, give painted stroke marks. Don't put sine wobble on the outer edge.
- **Seam.** The arc must not cross the ±180° seam of `atan` (the left horizontal). For a character facing left, or a swing that rises, mirror `p` before the angle maths. That case is untested, so check it with a strip.

## Tip glint shader

Place the 420 px quad on the blade tip at contact. For the Hero that was (1332, 728).

```glsl
// Sword-tip glint at contact (SlotVFX custom/expression). Quad centred on the blade tip at contact.
// ---- Fit block ----
float CLIP = 2.0;      // clip length in s (same clock as the arc)
float QUAD = 420.0;    // vfxEffect.shaderWidth = shaderHeight
float T_HIT = 0.21;    // contact, s (same as the arc)
float BLADE = 20.0;    // blade direction at contact, degrees (0 = right, +90 = down)
// ---- Body ----
float t = p_time * CLIP;
vec2 d = (p_uv - 0.5) * QUAD;
float rr = length(d);
float k = smoothstep(T_HIT - 0.03, T_HIT - 0.014, t) * (1.0 - smoothstep(T_HIT + 0.025, T_HIT + 0.11, t));
float e = smoothstep(T_HIT - 0.02, T_HIT + 0.09, t);
float th = radians(BLADE);
vec2 ax = vec2(cos(th), sin(th));
vec2 ay = vec2(-ax.y, ax.x);
float s = dot(d, ax);
float c = dot(d, ay);
float L1 = mix(150.0, 195.0, e);
float w1 = mix(12.0, 5.0, e);
float sp1 = max(0.0, 1.0 - abs(s) / L1);
float f1 = (1.0 - smoothstep(0.0, w1 * pow(sp1, 1.2) + 0.8, abs(c))) * smoothstep(0.0, 0.55, sp1);
float L2 = mix(100.0, 65.0, e);
float sp2 = max(0.0, 1.0 - abs(c) / L2);
float f2 = (1.0 - smoothstep(0.0, 7.0 * pow(sp2, 1.2) + 0.8, abs(s))) * smoothstep(0.0, 0.55, sp2) * 0.9;
float aa = atan(d.y, d.x);
float kk = 8.0;
float id = floor(aa / 6.28318 * kk + 0.5);
float fr = aa / 6.28318 * kk + 0.5 - id - 0.5;
float Lr = 45.0 + 50.0 * hash(id * 7.3 + 1.0);
float ray = (1.0 - smoothstep(0.0, 0.06 * (1.0 - rr / Lr), abs(fr))) * step(rr, Lr) * 0.5 * (1.0 - rr / Lr);
float core = 1.0 - smoothstep(6.0, 32.0 * (1.0 - 0.5 * e), rr);
float halo = exp(-rr / 55.0) * 0.65 * k;
float b = clamp(max(max(f1, f2), max(ray, core)), 0.0, 1.0) * k;
vec3 cc = mix(vec3(1.0), vec3(0.55, 0.85, 1.0), smoothstep(0.15, 0.9, rr / 170.0));
float A = b + halo * (1.0 - b);
vec3 C = (cc * b + vec3(0.4, 0.8, 1.0) * halo * (1.0 - b)) / max(A, 0.001);
out_color = C * p_intensity;
out_alpha = clamp(A, 0.0, 1.0);
```

The streak runs along the blade, with a shorter cross streak, short rays, a hot core and a soft halo. It lasts about 5 frames. The streak ends fade out; when they thinned to hairlines they read as scratches.

## Contact sparks

| Setting | Value |
|---|---|
| `emissionBursts` | `[{count: 22, time: T_HIT − 0.02}]`, `emissionRate` 0 |
| `sourcePosition` | The blade tip at contact |
| `angle` / `angleVariance` | 90 / 180 |
| `speed` / `speedVariance` | 380 / 200 |
| `damping`, `gravity` | 2.5, `{x: 0, y: 350}` |
| `lifeSpan` / `lifeSpanVariance` | 0.5 / 0.2 |
| `startSize` / `startSizeVariance` / `endSize` | 18 / 8 / 0 |
| `blendMode` | `add_soft` |
| `colorRamp` | white a1 → (140, 235, 255) a0.95 at 0.35 → (40, 130, 255) a0 |
| `stretchVelocityGuided` | false (when on, the sparks drew as long lines) |

Check the sparks with `slotfx_check_particle_effect` using `role: "burst"` and `loop: false`. Without `loop: false`, a one-shot burst gets a "first" warning that doesn't apply.

## Rejected on the way (don't repeat)

- **Particle ribbon following the tip.** Several ribbons became parallel wires.
- **`meshEffect` with `meshPreset: "slashArc"`.** No preset values were applied in this build.
- **An arc that slid outward or pulled back after contact.** It read as slow motion.
- **A looping review.** The user wanted to watch a one-shot attack play once.
- **A slash that ended with the attack.** The user wanted it to stay and fade after the hit.
- **Hairline flare streaks**, and **sparks with velocity stretch** (they drew long lines).

## Acceptance

1. Render a strip at swing start + 0.02 s, mid swing, contact − 0.03 s, contact, contact + 0.02 s, + 0.07 s, + 0.13 s and + 0.2 s.
2. Confirm the head sits on the blade during the swing and the ring does not move after contact.
3. Confirm the fade thins the ring and wears it away from the tail, rather than only dimming it.
4. Confirm the sparks start at the tip.
5. Ask the user to play it once at normal speed. A good strip does not prove the motion.
