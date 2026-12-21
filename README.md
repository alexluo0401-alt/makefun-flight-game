[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/alexluo0401-alt/makefun-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/alexluo0401-alt/makefun-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

# Skyline Run

A self-contained arcade flight game: thread ten glowing rings through a snow-capped valley, then land on runway 09 before the clock runs out. Everything is drawn at runtime in Canvas 2D — no images, fonts, audio files, or network requests.

## How to play

Open `game/index.html` directly in any modern browser (double-click works — no server needed). Press `Enter` or `Space` on the title screen, fly the ring course, and set it down gently on the runway.

- Fly through the 10 rings **in order** — only the next ring glows gold, and the HUD arrow always points to it.
- After the last ring, turn toward **runway 09** and land heading east.
- You have **150 seconds** from takeoff.

## Controls

| Input | Action |
| --- | --- |
| `↑` / `↓` or mouse up/down | Pitch (climb / descend) |
| `←` / `→` or mouse left/right | Bank (turn) |
| `Shift` or `W` | Throttle up |
| `Ctrl` or `S` | Throttle down |
| `Enter` / `Space` | Start, restart |

Mouse steering takes over once you move the pointer; touching the arrow keys hands control back to the keyboard.

## Rules & scoring

- **Ring** = 100 pts, **dead-centre pass** = +50 pts.
- **Landing** = 500 pts, plus a flare bonus for a gentle sink rate.
- **Time bonus** = 10 pts per second left on the clock.
- Too slow near the ground? The wing stalls and the nose drops — keep the airspeed up.
- Touching terrain, hitting a mountain, a hard landing, or running out of time ends the flight.
- Fly through all ten rings before landing: the runway is live but the ring score is where the points are.
- Your best score is stored locally in the browser.

## HUD

Airspeed, altitude, vertical speed, throttle, heading compass strip, artificial-horizon attitude ball, score, ring progress (with per-ring pips), mission countdown, and a glowing direction arrow to the next ring or the runway.

## Screenshot modes

Append a query string to the file URL to jump straight to a posed scene:

- `game/index.html?shot=start` — title screen over the valley, with the first ring ahead.
- `game/index.html?shot=play` — mid-flight, banked and approaching ring 4 with the full HUD.
- `game/index.html?shot=end` — successful-landing screen with the score breakdown over the runway.

Each mode renders a deterministic, fully composed frame immediately on load; clouds, ring pulse, and camera sway keep it subtly alive.

## Technical notes

- Single file, ~45 KB, zero dependencies, fully offline.
- Canvas 2D pseudo-3D renderer: perspective-projected terrain ribbon, procedural mountains, river, field patchwork, villages, trees, runway with approach lights, and instanced cloud sprites.
- Delta-time `requestAnimationFrame` loop; device-pixel-ratio aware and fully responsive.
- WebAudio chimes/tones are synthesised on the fly and only start after your first key press.

## Packaging

The deliverable is just `game/index.html`. Copy that one file anywhere and open it — no build step, no assets, no server. `README.md` is the only companion file and is not needed to run the game.
