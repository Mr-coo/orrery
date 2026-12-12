# Orrery

A polyrhythm instrument you play by arranging a small solar system.

Each ring holds one planet that laps the sun a whole number of times per cycle. Every time a planet crosses the meridian line at the top, it sounds its note. All rings share one cycle, so the planets drift apart, interleave their notes, and fall back into line together at the top of every cycle. Three against four, seven over eight and a ten-ring pendulum wave all come from the same rule.

## Try it

Open `index.html` in a browser (or serve the folder with `python -m http.server`) and press **Play**.

- **Presets**: First light, Three against four, Seven over eight, Hirajoshi rain, Pendulum wave
- **Per ring**: beats per cycle (1 to 24), note (three octaves of the chosen scale), mute, remove
- **Global**: scale (6 options), key, voice (Bell, Wood, Glass), cycle length (3 to 40 s), volume
- **Shuffle the sky**: a random but musical arrangement
- **Share code**: copy a short text code such as `orrery1:8:pentatonic:0:bell:6.7,5.5,4.4,3.2,2.0`, or paste one and load it
- **Undo**, plus keyboard control: `P` play, `1` to `0` select ring, arrows change beats and note, `M` mute, `Ctrl+Z` undo
- A live explainer under the instrument counts the notes per cycle, the number of distinct moments they land on, the tightest gap between two notes, and how often the first two rings coincide (gcd of their beats)

## How it is built

One HTML file, no build step, no dependencies besides two Google Fonts.

- **Sound**: Web Audio API. Each note is a two-operator FM voice (carrier plus decaying modulator), panned per ring, through a compressor and a filtered feedback delay whose time follows the cycle length. Nothing is sampled.
- **Timing**: a lookahead scheduler (the "tale of two clocks" pattern) schedules notes 150 ms ahead against `AudioContext.currentTime`, driven by a Web Worker timer so background tabs keep time. Visuals read the same audio clock, so the strike flash lands on the note.
- **Drawing**: Canvas 2D at device pixel ratio. Planets are lit from the sun, with a shadow on the far side, a fading trail and a coral ripple when they strike. A line through the planets traces the changing constellation, and the meridian flashes when every ring realigns.
- **State**: remembered in `localStorage`. The share code format is validated, with readable error messages.
- **Accessibility**: every control is a native button, select or input with a visible focus ring and 44 px targets. The canvas has a live text description, and trails and ripples are turned off under `prefers-reduced-motion`.

## Design

The look comes from cyanotype star charts: Prussian blue ground, paper-white engraved lines, and one coral accent reserved for the moment a note sounds. Titles are set in Fraunces for the old-print feel, and the controls in Figtree.
