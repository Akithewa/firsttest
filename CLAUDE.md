# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This repository contains browser-based games built as self-contained single HTML files. No build tools, package managers, or dependencies — open the file directly in a browser to run.

## Architecture

Each game is a **single `.html` file** containing all HTML, CSS, and JavaScript inline. The structure within each file follows this pattern:

1. **Constants & Config** — canvas dimensions, game-object sizes, palette, scoring
2. **Audio Engine** — synthesized sounds via Web Audio API (no external assets)
3. **Level/Data Definitions** — static data arrays (levels, layouts)
4. **Game State** — plain objects/variables for current game state
5. **Entity Logic** — update functions for game objects (paddle, ball, bricks, power-ups)
6. **Collision Detection** — AABB with sub-step movement to prevent tunneling
7. **Game Loop** — `requestAnimationFrame` loop calling `update()` then `draw()`
8. **Input Handling** — keyboard (`keydown`/`keyup`), mouse, and touch events

## Conventions

- **No external assets** — sounds are synthesized with Web Audio API, fonts loaded via Google Fonts `@import`
- **Canvas scaling** — canvas has a fixed logical size (e.g. 480×600); CSS scales it to fit the viewport
- **State machine** — game flow is controlled by a `state` string (`TITLE`, `PLAYING`, `PAUSED`, `LEVEL_CLEAR`, `LIFE_LOST`, `GAME_OVER`)
- **Section comments** use `// ─── SECTION NAME ───` as markers within the script
- **Persistence** — high scores saved to `localStorage`
