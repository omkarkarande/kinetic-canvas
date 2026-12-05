# Kinetic Canvas

![Made with AI](https://img.shields.io/badge/Made%20with-AI-D97757)
![Designed by Human](https://img.shields.io/badge/Designed%20by-Human-8A2BE2)

Animated full-screen WebGL2 canvases — generic motion art that also happens to
work well as live desktop wallpapers via [Plash](https://github.com/sindresorhus/Plash)
on macOS.

Each canvas is a single self-contained `index.html`: one fragment shader,
no dependencies, no build step. Open it in any modern
browser and it runs.

## Canvases

All three canvases start in controlled mode. To use the original noise, set
`NOISE_MODE = 'default'` near the top of a canvas's `index.html` and reload.

### `dithered/`

A moving arc controls the density of white pixels in each 8×8 Bayer tile.

| Controlled arcs · real time | Original FBM · 3× speed |
| --- | --- |
| ![Dithered controlled arcs](dithered/demo-controlled.gif) | ![Dithered original noise](dithered/demo.gif) |

### `dotted/`

A moving arc changes dot radius across a fixed halftone grid.

| Controlled arcs · real time | Original FBM · 3× speed |
| --- | --- |
| ![Dotted controlled arcs](dotted/demo-controlled.gif) | ![Dotted original noise](dotted/demo.gif) |

### `fluted/`
**Fluted Glass** starts in controlled mode: defined arcs with moving bends,
shadows, and amber/teal color changes. Select the pattern near the top of
`fluted/index.html`, save, and reload the page in Plash:

```js
const NOISE_MODE = 'controlled'; // Selected: animated arcs and color flow.
// Use 'default' to restore the original domain-warped noise and color drift.
```

`default` preserves the original noise, glass, and grain. `controlled` uses the
phone composition's arcs and uneven shadows with visible flow and a traveling
amber/teal color field. Both modes fill the desktop, run at up to 24 fps with
DPR 1, and pause rendering while hidden.

`SPEED` controls both modes (`0` freezes all motion and color changes).
`COLOR_MODE = false` makes either monochrome. Controlled mode also exposes
`ARC_MOTION_MULTIPLIER`, `ARC_SCALE`, and `ARC_GRAIN_STRENGTH`.

These two previews play at **real-time speed**:

<table>
  <tr>
    <td><img src="fluted/demo-controlled.gif" alt="Selected controlled arcs with animated color" style="border-radius: 12px" /></td>
    <td><img src="fluted/demo-color.gif" alt="Original animated fluted noise" style="border-radius: 12px" /></td>
  </tr>
  <tr>
    <td align="center"><sub><code>NOISE_MODE = 'controlled'</code> · selected</sub></td>
    <td align="center"><sub><code>NOISE_MODE = 'default'</code></sub></td>
  </tr>
</table>

## Shared design

The desktop canvases share these conventions:

- A WebGL2 fragment shader fills the viewport
- Controlled mode animates seeded arcs. Default mode uses the original warped noise.
- Per-reload randomized time and spatial offset — every launch looks different
- DPR capped at 1.0, frame rate capped (15–24 fps) — cheap enough to run always-on
- Visual tunables are GLSL `const`; each canvas’s `NOISE_MODE` flag is near the top of its JavaScript

## Running locally

Just open the file:

```sh
open dithered/index.html
```

Or serve the repo over HTTP (any static server works):

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/dithered/
```

Requires a browser with WebGL2 (Safari 15+, Chrome, Firefox, modern Edge).

## Using as a Plash live wallpaper

[Plash](https://github.com/sindresorhus/Plash) is a free macOS app that turns
any web page into your desktop wallpaper.

1. Install Plash from the [Mac App Store](https://apps.apple.com/app/plash/id1494023538).
2. Click the Plash menu-bar icon → **Open URL…**
3. Point it at one of the canvas files. Two options:
   - **Local file (simplest):** paste the absolute `file://` URL, e.g.
     `file:///Users/you/path/to/kinetic-canvas/dithered/index.html`
   - **Served over HTTP:** run a local static server (see above) and use
     `http://localhost:8000/dithered/`. Useful if you want to edit and hit
     reload without re-pasting URLs.
4. Recommended Plash settings:
   - **Reload interval:** off (these canvases don't need reloading — they
     animate continuously and re-randomize on every load)
   - **Browsing mode:** off (no interaction needed)
   - **Invert colors:** your call — the dithered and dotted canvases are white
     on black; inverting gives black on white.
   - **Opacity / Dimming:** taste. Plash dims automatically on top of bright
     windows, which works fine with these.

Plash pauses the WebView when the desktop is fully occluded by other windows,
so these canvases don't burn GPU when you can't see them.

### Tweaking a canvas for your setup

Visual tunables live as `const` values in each fragment shader — look for the
`Tunable constants` block. Common visual controls:

- `SPEED` — animation speed (0 = frozen)
- `ZOOM` — noise field scale in default mode
- `ARC_SCALE` / `ARC_MOTION_MULTIPLIER` — arc scale and motion rate in controlled mode
- `STRIPE_WIDTH` — glass pane width in fluted
- `BRIGHTNESS` / `DOT_COLOR` / `GLASS_COLOR` — overall brightness
- `FADE_TOP` / `FADE_BOTTOM` / `FADE_LEFT` / `FADE_RIGHT` — per-edge vignette

Edit, save, tell Plash to reload the page (or just re-open the URL).
