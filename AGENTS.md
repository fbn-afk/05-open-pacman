# AGENTS.md

## Project
Vanilla JS Pac-Man clone (HTML/CSS/JS, no build step). README, code comments, and UI copy are in Spanish — keep new user-facing text and comments in Spanish.

## Run / verify
- No `package.json`, bundler, lint, or test suite; do not invent npm commands.
- Verify changes manually by opening `src/index.html` in a browser (or serving `src/` with any static server).

## Architecture / load order
- Classic (non-module) scripts loaded in strict order in `src/index.html`: `js/maze.js` → `js/game.js` → `js/render.js` → `js/main.js`. They share globals via `window.*`; don't add `import`/`export` or reorder tags without updating `index.html`.
- `maze.js`: `MAZE_STR` (31 rows × 28 chars) parsed into numeric `MAZE` (0 empty, 1 wall, 2 dot, 3 ghost door). Exports `MAZE`, `TUNNEL_ROW`, `PACMAN_START`, `GHOST_STARTS`. `MAZE` is pristine and never mutated.
- `game.js`: rules and state. `createGame()` deep-copies `MAZE` into `game.grid` and clears Pacman's start tile; `update(game)` moves actors, handles collisions/lives, and checks win. Exports `createGame`, `update`, `DIRS`.
- `render.js`: all canvas drawing and HUD; reads `game.grid`, not `MAZE`. Exports `draw`.
- `main.js`: `requestAnimationFrame` loop, arrow-key movement, overlay screens (`start`/`playing`/`won`/`lost`).

## Game conventions / gotchas
- Grid is 28×31 cells. `TILE = 20` in `render.js` must match canvas size `560×620` in `index.html` and `#game-wrap` in `css/style.css`.
- Actors move in fractional cells per frame; integer alignment checks (`aligned()`) gate turning, dot eating, and ghost decisions. Keep speeds that align on cells (Pacman `0.125`, ghosts `0.1`).
- Horizontal tunnel wrapping only applies on `TUNNEL_ROW` (row 14). Pacman is blocked by tile `3` (door) via `isWall`; ghosts can pass.
- Ghost kinds: `hunter` (Manhattan chase) and `random`.
- Coordinates are top-left cell origin (`x` right, `y` down).

## Spec-driven workflow
- `/spec` and `/spec-impl` skills are vendored in `.agents/skills/` and pinned in `skills-lock.json` (upstream: `Klerith/fernando-skills`).
- Specs go in `specs/NN-slug.md` following `.agents/skills/spec/template.md`; workflow flags live in `specs/.spec-config.yml` (defaults: `AutoCreateBranch: true`, `AutoCommitSteps: false`).
- `/spec-impl` only proceeds on specs whose state means `Approved` and creates/switches to branch `spec-NN-slug`.
