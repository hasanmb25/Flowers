# Flowers

A small collection of generative, audio-reactive 3D flower scenes. Each one is a single self-contained HTML file. It uses raw WebGL and the Web Audio API, with no dependencies, build step or assets.

| # | Page | Title |
|---|------|-------|
| I | [`midnight-bloom.html`](midnight-bloom.html) | Midnight Bloom |
| II | [`moonglow.html`](moonglow.html) | Moonglow |
| III | [`ember-lily.html`](ember-lily.html) | Ember Lily |

## Ember Lily

A lily built from a procedural point cloud and lit by a cool cyan key light and a warm orange accent. Its petals carry dew, pollen, sparks, fine hairs and bokeh. A synthesized soundtrack, *Ember & Ice*, plays with it, and the flower's glow and hair motion pulse with the audio level.

### Run it

Open `ember-lily.html` in any modern browser with WebGL support, then click the screen to start. You can also serve the folder locally:

```bash
python -m http.server 8000
# open http://localhost:8000/ember-lily.html
```

### Controls

| Input | Action |
|-------|--------|
| Click (intro screen) | Bloom the flower and start the audio |
| Mouse move | Orbit and tilt the camera slightly |
| `Space` | Pause or resume the animation |
| `M` | Mute or unmute the sound |
| Nav pills (I / II / III) | Switch between the scenes |
| Sound button | Toggle audio |

The HUD fades out and the cursor hides after a few seconds of inactivity.

### How it works

- **Point-cloud rendering**: Petals are parametric surfaces (curvature profile, width, ruffles, twist and bend). They are sampled into tens of thousands of points, which are drawn with WebGL in several layers: opaque points, hair lines, connection lines, additive glow (dew, pollen, sparks) and bokeh discs.
- **Deterministic**: A seeded LCG random generator makes the flower the same on every load.
- **Procedural audio**: The music is synthesized live with Web Audio oscillators. There are no audio files. Playback pauses when the tab is hidden.
- **Responsive**: The canvas scales to the window, and the device pixel ratio is capped at 2 for performance.

## Requirements

- A browser with WebGL and Web Audio support (current Chrome, Edge, Firefox or Safari).
- A GPU capable of drawing a large number of points. Integrated graphics are fine.

## Project structure

```
flowers/
├── midnight-bloom.html
├── moonglow.html
├── ember-lily.html
└── README.md
```

## License

Add a license of your choice before publishing, for example MIT.
