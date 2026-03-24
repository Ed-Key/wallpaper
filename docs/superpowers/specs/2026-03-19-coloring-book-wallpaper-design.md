# Coloring Book Sky Wallpaper — Design Spec

## Overview

Animate the actual Chance the Rapper "Coloring Book" album cover as a live macOS desktop wallpaper using Plash (a macOS app that renders web pages as wallpaper). The clouds in the sky drift and morph slowly, creating a dreamy, living painting effect. Chance and the advisory logo remain static in the foreground.

## Goals

- Faithfully reproduce the Coloring Book album cover as an animated wallpaper
- Clouds drift horizontally and morph/breathe using shader-based UV distortion
- Extend the sky gradient seamlessly to fill widescreen (16:10) displays
- Run 24/7 at minimal CPU cost (<2% on Apple Silicon)
- Deploy locally via Plash, later to GitHub Pages

## Non-Goals (for v1)

- Weather reactivity (rain, snow, time-of-day palette shifts) — future feature
- Star field / twinkling — future feature
- Geolocation — future feature
- Music reactivity — future feature

## Prerequisites

Before implementation begins:

1. **`chance-cutout.png` must be created** — see Image Preparation section below. The foreground layer depends on this file existing.
2. **Canonical source image confirmed** — `1280x1280.jpg` is the canonical source. `ColoringBook_Chance.jpg` (500x500) is a lower-res duplicate and can be removed.

## Architecture

### Two-Layer Compositing

1. **Background layer**: The original 1280x1280 album art loaded as a Three.js texture. A custom fragment shader applies slow, noise-based UV distortion to create cloud drift + morphing. The distortion is applied to the entire image but fades via a vertical gradient mask (full intensity at top, zero at bottom third where Chance is).

2. **Foreground layer**: Chance + advisory logo extracted as a transparent PNG (`chance-cutout.png`), rendered as a second textured plane on top. This cleanly masks any distortion artifacts in the Chance region.

3. **Sky extension**: For pixels beyond the left/right edges of the square image, a horizontal fade-out zone (~80px in UV space) blends the image edges into a pure procedural gradient (`skyTop` → `skyBottom`). This avoids banding from edge-column repetition. The distortion effect extends into these gradient regions for seamless blending.

### Migration from Existing Codebase

The current `index.html` contains a weather-reactive architecture (WeatherService, palette blending, animation loop). For v1:

- **Replace** the current rendering code (sky shader, animation loop, palette blending) with the two-layer compositing approach
- **Preserve** the `WeatherService` class and `CONFIG.palettes` as commented-out or inert code — these will be re-integrated when weather features are added in a future version
- **Preserve** the `lerpColor` / `blendPalette` utility functions for future use

### File Structure

```
sky-wallpaper/
├── index.html              (single file: CSS, shaders, JS)
├── 1280x1280.jpg           (original album art — background texture)
├── chance-cutout.png        (Chance + logo — transparent foreground)
├── PROJECT_SPEC.md
├── CLAUDE.md
└── docs/superpowers/specs/  (this spec)
```

### Tech Stack

- Three.js r128 via CDN (already in project)
- Custom GLSL fragment shader for UV distortion
- Ashima's webgl-noise simplex noise (GLSL snippet inlined in the shader — see https://github.com/ashima/webgl-noise)
- Vanilla JS — no framework, no build tools
- Single `index.html` with all code inline

## Cloud Animation Shader

### Noise Implementation

The shader uses Ashima's `snoise` (simplex noise) function, inlined directly in the fragment shader source. This is the standard approach for GLSL noise — a self-contained ~40-line function with no external dependencies. Three.js r128 does not include noise functions, so we must embed it.

### How It Works

The fragment shader samples the album art texture but offsets UV coordinates using layered simplex noise:

- **Drift**: A slow, constant offset added to the X coordinate. Clouds appear to slide horizontally at ~1-2 pixels/second — barely noticeable moment-to-moment, visible over minutes.
- **Morphing**: A time-varying 2D noise function warps UVs in both X and Y. Noise evolves slowly (~30-60 second cycles), making cloud edges breathe and shift shape.

### Shader Uniforms (Tunable)

| Uniform | Description | Default | Notes |
|---------|-------------|---------|-------|
| `uTime` | Elapsed time in seconds | auto | Passed from JS each frame |
| `uDriftSpeed` | Horizontal cloud drift speed | 0.00015 | Multiplied by `uTime` for X offset |
| `uMorphIntensity` | Max UV displacement | 0.003 | In UV space (0-1); ~3.8px at 1280px resolution |
| `uMorphSpeed` | Breathing/morphing cycle speed | 0.002 | Controls noise time evolution |
| `uNoiseScale` | Noise pattern scale (larger = smoother) | 3.0 | Multiplied into noise input coordinates |

All values are in UV-normalized space (0.0–1.0) unless otherwise noted.

### Distortion Mask

A vertical gradient controls distortion intensity:
- Top 2/3 of image: full distortion (sky + clouds region)
- Bottom 1/3: fades to zero (Chance's body region)
- Implemented as `smoothstep(0.33, 0.66, vUv.y)` in the fragment shader
- This ensures the figure area stays stable even before the foreground overlay

## Widescreen Extension

The album art is square (1:1) but the display is ~16:10:

1. The image is centered at full height
2. Beyond the left/right edges of the square image, a **horizontal fade zone** (~80px, or ~0.06 in UV space) smoothly blends the image into a procedural gradient
3. The gradient matches the album's coral-pink palette (`skyTop` → `skyBottom`)
4. The cloud distortion effect extends into the gradient regions for seamless visual continuity
5. Result: the image naturally fills the display with no visible boundaries or banding

## Image Preparation

### Extracting Chance (One-Time Prerequisite)

**Primary approach** — Use `rembg` (Python AI background removal):

```bash
pip install rembg
rembg i 1280x1280.jpg chance-cutout.png
```

**Validation**: After extraction, visually check the cutout for:
- Clean edges around Chance's hat, shoulders, and face
- The advisory logo — if `rembg` removes it, re-composite manually
- Any sky bleed-through at the figure's painted edges

**Fallback** — If `rembg` produces poor results on this painterly/illustrated image:
1. Use macOS Preview's "Instant Alpha" (Select → Instant Alpha, click sky areas)
2. Or use GIMP's "Fuzzy Select" tool to select the sky and delete it
3. These manual approaches take ~10-15 minutes but give full control over edge quality

### Source Image

- Canonical: `1280x1280.jpg` (1280x1280 JPEG)
- `ColoringBook_Chance.jpg` (500x500) is a duplicate and should be removed
- Acceptable for painterly art style; can be upgraded to higher-res later
- The soft brush strokes of the illustration hide resolution limits well

## Performance

| Metric | Target |
|--------|--------|
| Draw calls | 2 (background quad + foreground quad) |
| CPU usage | <2% on Apple Silicon |
| Frame rate | Native display refresh (60Hz/120Hz) — no throttling |
| Pixel ratio | Capped at 2x |
| GPU memory | ~12.5MB (two 1280x1280 RGBA textures) |

### Frame Rate

Run at native display refresh rate (60Hz or 120Hz on ProMotion Macs) — no throttling. With only 2 draw calls and a simple noise shader, the render cost per frame is negligible. Running at full refresh rate ensures the cloud drift and morphing appear buttery smooth. Use delta-time (`timestamp` from `requestAnimationFrame`) for animation speed so the motion is consistent regardless of refresh rate.

No particles, no geometry, no physics — just two textured planes and a noise shader.

## Deployment

1. **Development**: Serve locally via `python3 -m http.server 8080` (required for texture loading — `file://` URLs block cross-origin texture fetches in some browsers)
2. **Plash (local)**: Point Plash at `http://localhost:8080`
3. **GitHub Pages (later)**: Push to repo, enable Pages, point Plash at the Pages URL

## Future Expansion Points

The architecture supports these additions without reworking the core:

- **Weather reactivity**: Re-enable the preserved `WeatherService` class; add uniforms to the shader that adjust palette colors based on weather API data
- **Stars**: Add a THREE.Points layer between background and foreground, visible when a `uNightFactor` uniform > 0
- **Precipitation**: Add particle system layer for rain/snow on top of everything
- **Time-of-day palette**: Modulate the sky extension gradient colors based on sunrise/sunset data from `WeatherService`
