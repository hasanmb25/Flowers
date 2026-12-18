# Flowers

Three generative 3D flowers with live synthesized music, drawn point by point in raw WebGL.

**[See it live → hasanmb25.github.io/Flowers](https://hasanmb25.github.io/Flowers/)**

[![The Flowers landing page, showing Midnight Bloom](preview.jpg)](https://hasanmb25.github.io/Flowers/)

## The live page

The landing page is one cloud of about 240,000 points. Pick a flower and the cloud comes apart and grows into it. Open one to enter its full scene, with sound.

| Scene | Music |
|-------|-------|
| [Midnight Bloom](https://hasanmb25.github.io/Flowers/midnight-bloom.html) | *Dewfall Nocturne*, electric piano and falling dew |
| [Moonglow](https://hasanmb25.github.io/Flowers/moonglow.html) | *Lumen*, glass chimes and night wind |
| [Ember Lily](https://hasanmb25.github.io/Flowers/ember-lily.html) | *Ember & Ice*, harp, music box and cello |

**Landing page:** hover, scroll, swipe or use the arrow keys to change flower.
**In a scene:** click to start, move the mouse to look around, `Space` to pause, `M` to mute.

## How it works

- Petals are parametric surfaces sampled into points, with separate layers for hairs, dew and bokeh.
- The music is generated live with the Web Audio API, and the flowers pulse with it.
- Each page is a single HTML file with no libraries, build step, 3D models or audio files.

## Run it locally

Clone the repo and open `index.html` in any modern browser.
