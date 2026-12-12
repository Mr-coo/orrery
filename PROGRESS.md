# Surprise project: checkpoint

If a session dies, a new one reads this file first and continues from the first unchecked box.
Resume command: `claude --continue` in this folder, or start fresh and say "continue PROGRESS.md".

## Concept

**Orrery**: a polyrhythm instrument you play by building a small solar system.

- Concentric rings orbit a center. Each ring holds N evenly spaced bodies (N = its beat count).
- A fixed meridian line points straight up. When a body crosses it, the ring sounds its note (Web Audio, synthesized, no samples).
- All rings share one cycle length, so 3 against 4 against 5 becomes a visible, audible pattern that phases back into unison.
- User controls: add/remove rings, beats per ring (1 to 16), pitch per ring (scale steps), mute, tempo (cycle length), scale (pentatonic etc.), play/pause, presets, randomize.
- Shareable: state encoded in `#name` style hash is not allowed in artifacts (only plain #name), so use a Copy button that copies a compact code, plus a paste box to load it.
- Keyboard: Space play/pause, arrow keys adjust selected ring, number keys select ring.
- Runs as one self-contained `index.html` (inline CSS/JS, Google Fonts only).

## Design direction (user delegated it: "surprise me, cool, portfolio")

- Read: interactive instrument / portfolio piece for curious visitors, cyanotype star-chart language, dial ENERGY 3 / RHYTHM 2 / MOTION 3.
- Palette: cyanotype Prussian blue `#163a8c` ground, paper white lines, one coral accent `#ff5a3c` for the strike flash. Night: deeper blue `#0b1f4f`.
  Why: cyanotype is the historic print process for star charts and botanical plates; the blue *is* the subject.
- Type: Fraunces (titles, has old-print character) + Figtree (UI). Why: printed-plate title, clean controls.
- Identity motif: engraved-plate rings with tick marks, the meridian line, coral flash on each strike.
- Antislop: mode "during" (applied because the user asked not to be interrupted). No em dashes, no fake stats, real working controls, 44px targets, focus rings, reduced-motion support.

## Checklist

- [x] Read artifact guides (pages + design)
- [x] Pick concept and direction (this file)
- [x] Write `index.html` (audio engine, canvas render, controls, presets, share code). Note: design changed to one planet per ring lapping N times per cycle.
- [x] Run in browser, click through every control, check console, check 400px width
- [x] Fix issues
- [x] Delivery Gate report (antislop)
- [x] Publish as artifact (publish_files, title "Orrery", icon "music"), give user the link
- [x] Write README.md for portfolio

## Status: DONE (2026-12-12)

Published: https://claude.ai/artifact/6a5KqtyGsKWp84hW3axhvd (slug 2d1be72b-c980-429e-99b3-b76e8f7a88ee, version 1797042146-d8a5, private to owner).
Ideas for later: export audio (needs a local build, the artifact sandbox blocks downloads), drag planets to set phase offsets, MIDI out.
