# Echo Labyrinth

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/Jasonranti24/echo-labyrinth-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/Jasonranti24/echo-labyrinth-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)


A maze you navigate by ear. The labyrinth is pitch black: press **SPACE** to ping,
and the sound wave lights up nearby walls for a moment before they fade back into
memory. Your minimap fills in cell by cell as you explore, the exit is marked with
a gold star, and every run is timed and counted (TIME / PINGS / MAP % / SCORE).

The catch: something blind is listening. Every ping tells the ghost where you are,
and it hunts by sound through the corridors. Sprint when you must, ping when you
dare, and clear all 10 levels — each one larger, each ping shorter-ranged.

## Play

Serve `game/` with any static server (or open `game/index.html` in desktop Chrome).
No build step, no network requests, no assets — sound is synthesized live.

- Move: WASD / arrow keys
- Ping: SPACE (3 charges, regenerates)
- Sprint: SHIFT (stamina-limited)
- Touch: on-screen D-pad + PING button on coarse pointers

Daily mode uses the same seed for everyone today (UTC); practice mode is random.
Screenshot scenes: `game/index.html?shot=start|play|end&seed=1` plays the real
rules forward with a BFS autopilot and freezes the frame.

## Design notes

Concept, balancing and references by Claude Haiku 5.5. Maze generation is an
iterative recursive backtracker with 8% braiding, seeded by FNV-1a + mulberry32.
The ghost is a three-state machine (idle / investigate / chase) pathfinding with
BFS; it hears pings within path distance 14, reacts after a delay, sometimes
misjudges the source, and loses the trail if you stay silent.

## Hand-in

`node main.ts` copies `game/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via `vendor/makefun-game.ts`.
