# Project memory

## Product intent & audience

- 3D city driving game (single-page, Three.js): procedural city with buildings, parks, trees, street lamps; drivable car plus on-foot character mode with enter/exit vehicle mechanic.
- Dual-input audience: desktop keyboard (WASD/arrows, E, Shift, Space) and mobile touch (joystick, action/run buttons, drag-rotate, pinch-zoom). UI text is Arabic — likely Arabic-speaking players.

## Brand personality & voice

- Playful, casual arcade feel (mode indicator uses emoji 🚗/🚶).
- UI copy in Arabic, concise instructional tone ("اقترب من السيارة واضغط ركوب").
- Aesthetic shifting toward cyberpunk: user requested replacing the casual human character with a 3D cyberpunk character.

## Visual design & UX direction

- Third-person chase camera with smooth damping; auto-follows car heading when idle >1.2s; pitch/zoom controls (drag + pinch/wheel).
- Mobile-first HUD: virtual joystick with knob, contextual action button, run/brake button, speed readout in km/h, mode label.
- Loader overlay fades out on first rendered frame; dynamic sun/shadows follow the player.
- On-foot character is now a procedural cyberpunk/cyborg (code-built, no external assets), replacing the earlier casual human: dark armored body with chrome parts, helmet with visor + glowing cyan eye-strip, pulsing pink neon antenna, flashing chest reactor, hydraulic limbs with cyan/pink neon strips on thighs, forearms, heels.
- Character animation is parametric (same rig contract as before): walk→run blend from speed, knee bend, counter-swinging arms, pelvis bounce, torso lean/twist. Neon lights pulse faster/brighter when running. Preferred pattern: shared `buildHuman(scene)` returning rig object + `animHuman(rig, speed, dt, t)` retained.
- Suggested (not yet done) world sync: neon signs, cyber sidewalk textures, robot footstep sounds, cyberpunk car passenger model.

## Decisions, constraints & rationale

- Vite web app with three.js npm dependency; game is the main page; build verified passing after character swap.
- Single-file-style game logic: custom collision resolution vs. buildings/parked cars, car body roll/pitch from steering/acceleration, delta-time-clamped loop (≤0.033s).
- Modes: 'foot' and 'car'; entering hides character mesh, exiting spawns player beside car; exit only allowed below ~3 speed.
- Cyberpunk character swap reused existing rig/animation system rather than rewriting movement — movement/controls unchanged for player.
- World bounds clamped to ±390; context menu disabled; touch uses pointer events with capture.

## Open questions & assumptions

- No `.bolt/prompt` exists yet; no explicit user instructions captured.
- Whether the whole world should be restyled to match cyberpunk theme (or only character) is unconfirmed.
- Whether other characters/NPCs or car passenger will use the cyberpunk rig is unknown.
- Arabic-only UI assumed; localization needs unconfirmed.
- Possible additions (missions, traffic, sound) still unknown.