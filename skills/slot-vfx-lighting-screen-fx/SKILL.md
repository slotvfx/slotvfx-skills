---
name: slot-vfx-lighting-screen-fx
description: "Light a SlotVFX scene and choose Screen FX with restraint: day, golden hour, dusk and night looks, day-to-night transitions, and when (and how much) to use bloom, vignette, chromatic aberration, film grain, letterbox, shockwave and slow motion."
---

Use with [motion-sequence](../motion-sequence/SKILL.md) for multi-shot videos and [slotvfx-mcp-authoring](../slotvfx-mcp-authoring/SKILL.md) for keys and read-back. Inspect the running app's schemas (`light2d.source`, `screenFx.stack`, `screenFx.params.<type>`) before relying on the version notes below.

# Lighting and Screen FX: what, when, how much

The art is the hero. Lights and Screen FX exist to tell the viewer the time of day, where to look and when something hits. If an effect does none of those in a shot, leave it off. The most common failure is a film-wide look (bloom, vignette, fringe, grain) left on in a phase where it does not belong, for example glowing, washed-out daylight.

## 1. Plan each phase before touching tools

Write one line per phase: time of day, key light direction, mood, and what the eye should go to. Then choose tools from this table. Do not apply one look and hope it fits every phase.

| Phase | Light | Screen FX |
|---|---|---|
| Day | One neutral ambient (#ffffff, intensity about 1.0): the art as drawn. No point lights. | None: no bloom, vignette, fringe or grain. |
| Golden hour / evening | Warm ambient (around #ffb07a, 0.85 to 0.95) crossfading from the day ambient. Give it at least a third of the clip so it reads. | None, or a very light vignette (0.25 or less). |
| Dusk / blue hour | Warm fades out while a cool night ambient fades in. Windows light up, then practical lamps switch on; a short flicker sells the switch. | Bloom may start here, tied to the lamps turning on. |
| Night | Dark cool ambient, a key light on the character, a rim light, moonlight, practical lamps with falloff. | Bloom (threshold about 0.6 or higher, intensity about 1), vignette 0.4 to 0.5, grain about 0.03. Chromatic only on impacts. |

Hold each phase about 1.5 s or longer, with 1 to 2 s transitions. If a phase cannot be identified from a single still, it is too short.

## 2. Screen FX: when to use what

- **Bloom:** only when something emits light (lamps, neon, muzzle flash, magic), mostly at night. Never in daylight or on a face close-up: it bleaches skin and white areas. Keep the threshold high (0.6 or more) so only real highlights glow. A short spike (for example 1 to 2 for 0.3 s) is fine on a big hit.
- **Vignette:** a gentle frame that pulls the eye to the centre at night or in a dramatic beat. 0.3 to 0.5, with a brief spike on impact. Off in bright daylight.
- **Chromatic aberration:** an impact accent only (a 0.1 to 0.3 s spike). A constant fringe reads as a lens fault and blurs line art.
- **Film grain:** 0.02 to 0.04, night or cinematic shots only. Not on clean daylight art.
- **Letterbox:** cinematic intros and outros only. Bars in, hold, bars out within about 0.5 s of clip time; not for a whole video.
- **Shockwave / ripple:** one per big impact (landing, explosion), under 0.5 s.
- **Slow motion:** one dramatic beat per clip (an opening or a big hit), not several.
- Never stack more than two clearly visible Screen FX at the same moment, except for a split-second impact.

## 3. SlotVFX mechanics (verified in app 0.9.8x)

- Lights are image layers with `light2d.source` (`kind` point, spot or ambient). They light every layer beneath them. Editor and recording only; game exports leave them out.
- Keyable per clip: `light.intensity`, `light.falloff`, `light.coneAngle`, `light.flicker`, `opacity`, `x`/`y`. **`light.color` is not keyable.** For a colour change, duplicate the ambient layer once per colour (day, sunset, night) and crossfade their intensities. Include those layers only in the clips that need them.
- A warm ambient at 1.0, or any ambient above about 1.1, overexposes the art. Daylight is #ffffff at about 1.0.
- **The Screen FX stack is project-wide.** Parameter keys stored in the stack (`params.<name>.keyframes`, written with `slotfx_set_property` `screenFx.stack`, entityId = project id) play in every clip that covers that time. Per-clip Screen FX (`screenFx.shotOverride`) and colour grading are planned features; check their status before use.
- Per clip, the only Screen FX timeline key is `screenfx` `active` (a true/false step). Use it to turn the whole stack off for day phases. It also hides the letterbox: if a day shot needs a letterbox, keep `active` on for that stretch and key bloom intensity to 0 there in the stack.
- Before changing stack keys, check every clip that plays that time range.
- `slotfx_render_layout` does not show the 2D camera zoom or the letterbox. Check those by pausing with `slotfx_set_playback` and calling `slotfx_capture_viewport`.
- Clip slow motion is `slotfx_set_clip_slow_motion`, not a timeline target.

## 4. Review (stills first; record only when the user approves the look)

1. Render a strip with one frame per phase. Each phase must be clearly different and readable.
2. Day frame: it should look like the plain art, with no glow, no dark corners and no fringe.
3. Close-ups: no bleached faces or white areas.
4. Night frame: every glow has a visible source.
5. Turn each Screen FX off once. If the shot looks no worse, remove it.
6. If stack keys changed, check that the other clips still look as approved.

Background reading: Unity "Making believable visuals" (post-processing), Sketchfab's guide to post-processing filters.
