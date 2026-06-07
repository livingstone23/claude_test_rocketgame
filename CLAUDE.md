# CLAUDE.md

# Global Claude Instructions
When reporting information, be extremely concise and sacrifice grammar for sake of concision

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

Open `index.html` directly in a browser, or serve locally:

```bash
npx serve .
# then open http://localhost:3000
```

No build step, no bundler, no dependencies.

## Architecture

Everything lives in two files: `index.html` (boilerplate shell with an 800×600 `<canvas>`) and `game.js` (all logic).

`game.js` is structured top-to-bottom:

- **Input** — `keys` / `justPressed` maps updated via `keydown`/`keyup`; `pressed(code)` consumes a one-shot press.
- **Classes** — `Bullet`, `Asteroid`, `Ship`, `Particle`. Each has `update(dt)` and `draw()`. Dead objects set `this.dead = true` and are filtered out each frame.
- **Game state** — module-level vars: `ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state` (`'playing' | 'dead' | 'gameover'`).
- **`update(dt)` / `draw()`** — main per-frame functions called by the `requestAnimationFrame` loop. `update` handles collisions, state transitions, and level progression; `draw` renders everything then the HUD.

Key constants in `Asteroid`: `RADII`, `SPEEDS`, `POINTS` (indexed by size 1–3). `wrap(v, max)` handles toroidal edge wrapping across both axes.
