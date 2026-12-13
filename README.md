# voidwarden-maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/ninahamdah/voidwarden-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/ninahamdah/voidwarden-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**VOIDWARDEN MAZE — Collect 12 Cores · Outrun the Warden · 20 Mazes · Timed Escape**

A dark indigo maze-chase. In each of 20 mazes, grab 12 void cores while the
Warden hunts you by the shortest path — its distance in steps is always on the
HUD and labelled in the scene. The exit stays locked until all 12 cores are
held; then it opens and you escape against par time. Dash, pulse, compass and
chalk tools, combo scoring, 3 hearts, campaign + daily seeded + endless modes.

- Move: WASD / arrow keys, or click a corridor to run there
- Tools: Shift dash, E pulse, C compass, Q chalk
- The right panel charts the map (percent charted) and the 20-maze campaign
- HUD: time vs par, steps, cores x/12, combo, Warden steps behind, score

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Plain static files, no build step, no network requests. `main.ts` hands the
game in: it copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` with the vendored make.fun library.

## License

MIT — see LICENSE.
