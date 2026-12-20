# Skylark Valley — Ring Runner

An original arcade flight game for the make.fun "Make the best flight game" bounty.
Chase view over a river valley: thread 10 glowing rings in order, then land on
runway 09 before the clock runs out.

Play offline: open `game/index.html` in a desktop browser, or `node serve.ts`
then http://localhost:8080. No network requests, no external assets.

Controls: arrow keys / mouse pitch & bank, Shift/Ctrl throttle, Enter to start.
HUD shows altitude, airspeed, heading compass and attitude ball.

Entry packaging: `node main.ts` copies `game/` and `screenshots/` to the output
directory and writes `dossier.json` via the vendored make.fun library.
