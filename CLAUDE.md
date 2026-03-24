# CLAUDE.md

## Project: Coloring Book Sky Wallpaper

This is a single-file HTML/JS app that renders a weather-reactive animated sky inspired by Chance the Rapper's "Coloring Book" album cover. It runs as a macOS desktop wallpaper via Plash.

### Key files
- `index.html` — The entire application (single file, inline JS/CSS)
- `PROJECT_SPEC.md` — Full spec with palette, weather API details, references, and architecture

### Tech
- Three.js r128 via CDN (already loaded in index.html)
- Open-Meteo weather API (no key needed, already set up in WeatherService class)
- Target: Hillside, NJ (40.6954, -74.2285)

### What's built
- Three.js scene with fullscreen sky gradient shader
- WeatherService class that fetches from Open-Meteo
- Palette system with 5 moods (dayClear, dayOvercast, sunset, nightClear, nightOvercast)
- Color lerping and smooth palette transitions
- Resize handling

### What needs to be built (marked with TODO in index.html)
1. **Cloud system** — Procedural cloud layers with parallax drift. Use sprite-based or shader-based approach. Multiple layers at different depths/speeds. Cloud density should react to `weather.cloudCover`.
2. **Star field** — THREE.Points particle system with twinkling shader. Only visible at night (fade in/out based on `weather.isDay`).
3. **Precipitation** — Rain streaks and/or snow particles. Activate based on `weather.isRaining()` / `weather.isSnowing()`. Intensity scales with precipitation amount.
4. **Visual polish** — The palette colors may need tuning to really nail the Coloring Book vibe. The gradient shader could be more complex (radial glow, not just linear).

### Aesthetic direction
- Subtle, dreamy, meditative
- Warm pink/coral/peach palette (NOT generic blue sky)
- Slow motion — clouds should barely drift
- Stars should gently twinkle, not strobe
- Everything should feel like a painting, not a simulation

### Performance constraints
- Runs 24/7 as a wallpaper — must be <5% CPU on Apple Silicon
- Cap pixel ratio at 2x
- Keep particle counts reasonable (<200)
- Weather fetches every 15 min only

### Testing
- Open `index.html` in browser or run `python3 -m http.server 8080`
- To test different weather states, modify the fallback data in WeatherService
- Deploy: push to GitHub and enable Pages, or `vercel --prod`
