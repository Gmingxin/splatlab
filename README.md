# splatlab — Gaussian Splatting Particle Renderer

<p align="center">
  <img src="docs/screenshot.png" alt="splatlab" width="800">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/zero--dependencies-single%20file-2ea44f" alt="zero dependencies">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">
  <img src="https://img.shields.io/github/stars/Gmingxin/splatlab?style=social" alt="stars">
  <img src="https://img.shields.io/badge/runs-offline-orange" alt="offline">
</p>

**Turn any photo into a living field of tens of thousands of glowing particles — in one HTML file, with zero dependencies.**

Built by [Mingxin Guo](https://github.com/Gmingxin), an engineer shipping AI tools and design-first interfaces, and an active contributor to the Gaussian splatting ecosystem (LichtFeld-Studio, brush, GaussianSplats3D).

> **Live demo:** open `index.html` locally, or enable GitHub Pages (Settings → Pages → Deploy from branch `main`) to host it at `https://gmingxin.github.io/splatlab/`.

## What it does

1. **Upload** any photo (JPG / PNG / WebP).
2. The image is downsampled to ≤ 800 px on an offscreen canvas, and every sampled opaque pixel becomes a **particle** — carrying its color, brightness, a random z-depth, velocity and phase.
3. Particles are rendered in real time on **Canvas 2D** as soft radial-gradient sprites with additive glow, animated by one of five motion models.
4. Drag to pan, scroll to zoom (0.5×–3×), and watch the live stats panel report particle count and FPS.

## Render modes

| Mode | Motion model |
|---|---|
| Standard | Gentle floating drift |
| Glow | Pulsing size oscillation |
| Flow | Wave-like lateral streaming |
| Sparkle | Random alpha flicker |
| Wave | Sine-wave vertical motion |

## Features

- 🖼️ **Image → particles**: brightness-aware sampling; only pixels with alpha > 128 become particles
- 🎨 **5 render modes** switchable while rendering
- 🎛️ **Parameter controls**: live sliders for particle size, animation speed and glow intensity
- 🖱️ **Interactive camera**: drag pan + wheel zoom
- 📊 **Live stats**: particle count, render FPS, current mode
- ⚡ **Zero dependencies**: pure vanilla JS + Canvas 2D, works offline

## Run it

Open `index.html` in any modern browser — that's it.

```bash
# or serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## How it works (under the hood)

- `GaussianSplattingRenderer` samples the uploaded image at a fixed rate (every 4th pixel on both axes), builds a particle array with per-particle color, depth, velocity and phase, and yields to the event loop during generation so the UI stays responsive.
- Each frame, the selected effect applies its motion model (drift / pulse / flow / flicker / sine wave), then particles are drawn as radial-gradient sprites; a glow pass adds additive bloom on bright particles.
- The animation loop tracks FPS and render progress, surfaced in the stats panel and progress ring.

## Why this exists

Gaussian splatting is rewriting how we capture and render 3D. splatlab is my lab for exploring that visual language on the web — starting from image-derived particles today, heading toward real `.ply` splat rendering in WebGL2.

## Roadmap

- [ ] WebGL2 renderer for 10× particle counts
- [ ] Import true 3D Gaussian splat `.ply` files (render real trained splats, not just image-derived particles)
- [x] Expose effect parameters (particle size, speed, glow intensity) in the UI
- [ ] Export the animated result as WebM / GIF

## Contributing

Issues and PRs welcome — especially render-mode ideas and performance wins.

If this sparked something, a ⭐ helps more people find it.

## License

[MIT](LICENSE)
