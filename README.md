# Aurora Drift GP

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/c/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/zhangbozbml/neon-kart-gp/rank.svg)](https://make.fun/c/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/zhangbozbml/neon-kart-gp/reward.svg)](https://make.fun/c/best-kart-racer-game-20261222-1600)

An original offline kart racer for the make.fun kart competition
(`best-kart-racer-game-20261222-1600`), rebuilt from scratch in a fresh
session: 8 karts, item boxes, drifting, 3 laps, podium finish.

Race 7 rival karts around the Sunset Coast Circuit: a seaside track with a
start gantry and painted grid, item boxes (Comet Boost, Bubble Shield, Peel
Trap, Coin Magnet), coins, drifting with mini-turbo, a 3-lap counter, live
standings, a minimap and a podium finish screen. All art is canvas vector
drawing and all sound is synthesized — no external assets, no network.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
npx serve game   # or any static server
```

- **W A S D / arrow keys** — drive
- **Shift** — drift (hold through a corner, release for mini-turbo)
- **Space** — use item
- **Mouse hold** — steer toward the pointer
- **P** pause · **R** restart

## Layout

- `game/index.html` — the whole game, static and offline
- `screenshots/` — real renders of the game
- `main.ts` — hand-in program: copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — the competition kit's dossier library, unchanged

MIT licensed; see `LICENSE`.
