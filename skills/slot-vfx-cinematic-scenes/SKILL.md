---
name: slot-vfx-cinematic-scenes
description: "Direct a SlotVFX scene or showcase video like a film: shot plan, 2D camera moves, lighting (day, golden hour, dusk, night and transitions), Screen FX with restraint (bloom, vignette, chromatic, grain, letterbox, shockwave, slow motion) and sound cues. Use before adding camera keys, lights or Screen FX, or when asked to make something cinematic."
---

Use with [motion-sequence](../motion-sequence/SKILL.md) for multi-shot videos, [slot-vfx-motion-craft](../slot-vfx-motion-craft/SKILL.md) for easing and beats, and [slotvfx-mcp-authoring](../slotvfx-mcp-authoring/SKILL.md) for keys and read-back. Inspect the running app's schemas (`camera2d.*`, `light2d.source`, `screenFx.stack`, `screenFx.params.<type>`) before relying on the version notes in section 6.

# Cinematic scenes in SlotVFX

An adjective makes you guess; a camera, light or FX instruction with a start, an end and a reason can be executed and reviewed. The art and the character are the hero. Every camera move, light and Screen FX must change what the viewer knows or feels, or tell them the time of day, or mark a hit. If it does none of those, leave it out. The most common failures are too much at once: a camera that never stops moving, and a film-wide glow, fringe and vignette left on where they do not belong.

## 1. Plan before keying

1. **Brief.** One sentence of story, the feeling the viewer should leave with, the duration, the delivery ratio (16:9, 1:1, 9:16) and the tempo if there is music (one beat = 60/BPM s).
2. **Beats.** List them. Put one held, quieter moment before the biggest beat. Shots or phases get shorter toward the climax.
3. **Shot / phase table.** For each beat write: purpose (what the viewer learns or feels), framing, camera move (type, direction, start → end, speed), light (time of day, key source), Screen FX (if any, and why), sound cue, duration. If a row has no purpose, cut it.
4. **Frame 0 is the poster.** Social platforms use the first frame as the thumbnail. Open on a composed, readable frame, never on black or a blur.

## 2. Camera (2D camera: x, y, zoom, rotation, follow, shake)

- **One main move per shot.** Two at most, joined by a trigger ("when he lands, the camera settles"). Everything else is a cut or a new clip.
- **Seal every move:** start frame, end frame, speed and ease, and what stays still. Ease in and out; land on a beat.
- **Static first.** If the action does not read with a locked camera, no move will save it.
- **Pick the move from the feeling:**

| Feeling / task | Move |
|---|---|
| Something changes inside the character, tension, focus | Slow push in (zoom up, ease), stop on the beat |
| Context, loneliness, "now see the whole world" | Pull out to the wide |
| Energy, travel, a chase | Follow (followTarget with smoothing) or a scrolling world |
| Impact, landing, explosion | Short shake (amplitude spike, decay under 0.5 s) |
| Calm, readable performance | Locked off |
| Dramatic intro | Slow motion + close-up on eyes + letterbox, then pull out and release to real speed |

- Push in = zoom toward the subject. A zoom and a pan together only when the subject would otherwise leave frame.
- Keep screen direction: if the character runs toward frame right, keep it that way for the sequence.
- For 9:16, prefer vertical and depth moves; lateral moves read narrow. Keep captions and UI safe zones clear.

## 3. Light

- **Every light has a source** the viewer could point to: sun, moon, lamp, neon, window, muzzle flash. One strong source and real shadow beats even, flat light.
- **Three-point on the character at night:** key (warm, from the main practical), fill at a quarter to half of the key, rim behind for separation.
- **Colour temperature carries time of day:** daylight neutral white; golden hour warm orange; tungsten lamps warm; moonlight and night ambient blue. Mixing warm practicals with cool moonlight is the classic night look.
- **Phases:**

| Phase | Light | Screen FX |
|---|---|---|
| Day | One neutral ambient (#ffffff, about 1.0): the art as drawn. No point lights. | None: no bloom, vignette, fringe or grain. |
| Golden hour / evening | Warm ambient (around #ffb07a, 0.85 to 0.95) crossfading from day. At least a third of the clip so it reads. | None, or a very light vignette (0.25 or less). |
| Dusk / blue hour | Warm fades out, cool night ambient fades in. Windows light, then practical lamps switch on (a short flicker sells it). | Bloom may start here, tied to the lamps switching on. |
| Night | Dark cool ambient, warm key on the character, blue rim, moonlight, practical lamps with falloff. | Bloom (threshold 0.6 or more, intensity about 1), vignette 0.4 to 0.5, grain about 0.03. Chromatic only on impacts. |

Hold each phase about 1.5 s or longer, with 1 to 2 s transitions. If a phase cannot be identified from a single still, it is too short.

## 4. Screen FX: when, and how much

- **Bloom:** only where something emits light (lamps, neon, muzzle flash, magic), mostly at night. Never in daylight or on a face close-up: it bleaches skin and white areas. Threshold 0.6 or more. A short spike (1 to 2 for 0.3 s) is fine on a big hit.
- **Vignette:** frames the eye toward the centre at night or in a dramatic beat. 0.3 to 0.5; brief spike on impact. Off in bright daylight.
- **Chromatic aberration:** an impact accent only (0.1 to 0.3 s spike). Constant fringe reads as a lens fault and blurs line art.
- **Film grain:** 0.02 to 0.04, night or cinematic shots only.
- **Letterbox:** intros and outros only; bars in, hold, bars out.
- **Shockwave / ripple:** one per big impact, under 0.5 s.
- **Slow motion:** one dramatic beat per clip.
- At most two clearly visible Screen FX at the same moment, except a split-second impact. Turn each one off once during review: if the shot looks no worse, remove it.

## 5. Sound

Sound makes a silent clip feel alive. Cue it from the shot table: footsteps on the character's footstep events, a sound on every shot, jump and landing, lamps buzzing on, and a music bed locked to the beat. Duck the music under big hits, drop to near silence before the biggest moment, and fade the tail. Use only sounds you have the right to use: generated or synthesized sounds, or properly licensed packs. Check the peak level (no clipping) and the sync against the video's visible events before delivery.

## 6. SlotVFX mechanics (verified in app 0.9.8x)

- Lights are image layers with `light2d.source` (`kind` point, spot or ambient); they light every layer beneath them. Editor and recording only; game exports leave them out.
- Keyable per clip: `light.intensity`, `light.falloff`, `light.coneAngle`, `light.flicker`, `opacity`, `x`/`y`. **`light.color` is not keyable**: duplicate the ambient layer per colour (day, sunset, night) and crossfade intensities, including those layers only in the clips that need them.
- A warm ambient at 1.0, or any ambient above about 1.1, overexposes. Daylight is #ffffff at about 1.0.
- **The Screen FX stack is project-wide.** Keys stored in it (`params.<name>.keyframes`, written with `slotfx_set_property` `screenFx.stack`, entityId = project id) play in every clip covering that time. Per-clip Screen FX (`screenFx.shotOverride`) and colour grading are planned; check their status first.
- Per clip, the only Screen FX timeline key is `screenfx` `active` (true/false step). It also hides the letterbox: if a shot needs a letterbox without glow, keep `active` on and key bloom intensity to 0 there in the stack. Before changing stack keys, check every clip that plays that time range.
- Camera keys: target `camera:scene`, properties `x`, `y`, `zoom`, `rotation`, `followTarget` / `followSmoothing` / `followOffsetX/Y`, `shakeAmplitude` / `shakeFrequency`.
- Clip slow motion is `slotfx_set_clip_slow_motion`, not a timeline target. It lengthens the recorded video: map clip time to video time before cueing sound.
- `slotfx_render_layout` ignores camera zoom and letterbox. Check those by pausing with `slotfx_set_playback` and calling `slotfx_capture_viewport`.

## 7. Review (stills first; record only when the user approves the look)

1. One frame per shot or phase in a strip. Each must be clearly different and readable.
2. Day: looks like the plain art, with no glow, dark corners or fringe.
3. Close-ups: no bleached faces or whites.
4. Night: every glow has a visible source.
5. Camera: every move has a start, an end and a reason; no shot moves the whole time.
6. Screen FX: each one earns its place (the turn-off test).
7. If stack keys changed, the other clips still look as approved.

## Credits

Camera move choices, the shot-table format and review checks are adapted from [shot-director](https://github.com/AustinZ21/cinematic-skills) (MIT). Lighting principles draw on the [Blender lighting and camera-cinematography skills](https://github.com/arjun988/blender-skills) (MIT) and [fal.ai cinematography](https://github.com/fal-ai-community/skills) (MIT). SlotVFX mechanics and the Screen FX limits come from SlotVFX production work.
