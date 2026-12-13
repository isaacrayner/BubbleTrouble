# CLAUDE.md — BubbleTrouble

Canvas-based Vanilla JavaScript game (no bundler, no framework, no npm build step) with single-player, 2-player local, and AI co-op modes, 10 progressive levels, power-ups, obstacles, rescue bubbles, and touch controls.

## File layout & strict script load order

All game modules live under `src/` and share the global scope via `<script>` tags in [`index.html`](index.html). **Order matters** — files must load before symbols they reference:

1. `src/constants.js` — fixed `1000×800` canvas setup, physics constants, global state (`gameRunning`, `gamePaused`, `gameOver`, `levelTransitioning`, `currentLevel`, `gameMode`)
2. `src/levels.js` — 10 level definitions, bubble spawning, completion bonuses
3. `src/obstacles.js` — per-level obstacles
4. `src/bubbles.js` — normal / golden (3× score, 1.5× speed) / boss (10 HP, 5× score) bubble physics and splitting
5. `src/player.js` — player state, lives, score, movement, `resetPlayers('new-game' | 'level-transition' | 'position-only')`
6. `src/powerups.js` — spawning, collection, `setTimeout`-backed durations
7. `src/projectiles.js` — harpoon/shot physics and lifecycle
8. `src/rescue.js` — co-op player revival bubbles
9. `src/floating-text.js` — fading score popups
10. `src/ai.js` — Player 2 AI for `'ai-coop'` mode
11. `src/input.js` — keyboard + mobile touch screen zones (left/right move, middle shoot; simulates keys)
12. `src/collision.js` — entity collision checks (splices hit entities directly)
13. `src/ui.js` — `drawEverything()` master render pass, HUD, overlays
14. `src/effects.js` — particles and sound helpers (`playSound`, background music, mute toggle)
15. `src/game.js` — startup `gameFunctions` validation cache, main `gameLoop()`, `updateGameSystems()`, state transitions

## Project-specific invariants & quirks

- **Function validation pattern:** `src/game.js` validates cross-module globals once at startup into `gameFunctions` (e.g. `if (gameFunctions.updateBubbles) updateBubbles()`). Register new cross-module entry points there (or guard with `typeof fn === 'function'`) rather than calling unguarded globals.
- **60 FPS delta-time normalization:** `src/game.js` computes `deltaTime = elapsed / (1000 / targetFPS)` so 60Hz/90Hz/120Hz/144Hz screens play identically. Scale all new movement (`+= v * deltaTime`), gravity/acceleration (`+= a * deltaTime`), damping (`Math.pow(d, deltaTime)`), and frame counters (`+= deltaTime`) by `deltaTime`.
- **Update & draw pairing:** Every transient visual system needs both an update call in `updateGameSystems()` (`src/game.js`) and a draw call in `drawEverything()` (`src/ui.js`) — in particular, keep `updateFloatingTexts()` wired in `updateGameSystems()` and `drawFloatingTexts()` in `drawEverything()` so popups age out and disappear.
- **Always clear `player.powerUpTimerId`:** Call `removePowerUp(player)` before applying a new power-up, transitioning levels, ending a game, or starting a new game so `setTimeout` callbacks never leak across states.
- **Guard updates on state:** Gate game updates on `gameRunning && !gamePaused`; reset arrays and timers in `startNewGame()` / `startNextLevel()`.

## Hosting & deployment

- **Cloudflare Workers static assets (production):** [`wrangler.jsonc`](wrangler.jsonc) serves `.` (filtering dev/config files via [`.assetsignore`](.assetsignore)) on `bubbletrouble.isaacrayner.com`. Deploy with `npx wrangler deploy`.
- **Docker / Nginx (self-hosted option):** [`Dockerfile`](Dockerfile) copies static files into `nginx:alpine` using [`nginx.conf`](nginx.conf) on port 80.
