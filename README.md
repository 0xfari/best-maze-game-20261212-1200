# Lantern Labyrinth
[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/0xfari/best-maze-game-20261212-1200/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/0xfari/best-maze-game-20261212-1200/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

An original procedural maze game for the make.fun **best-maze-game** competition.
You are the keeper of a small lantern, descending into five seeded labyrinths.
Gather the **3 sun shards** hidden in each maze to unseal the exit portal,
evade the wisps that hunt you through the corridors, and escape before your
flame — the countdown timer — dies.

Pure canvas + WebAudio in a single `game/index.html`. No assets, no libraries,
no network requests: it runs offline from static files in a desktop browser.

## How to play

1. Pick a difficulty (Wanderer / Keeper / Warden) and a starting level on the
   title screen. The preview shows the actual seeded maze you are about to enter.
2. Explore by lantern light. The minimap fills in as you walk, and shard
   beacons glow through the dark so you can hunt by light.
3. Collect all **3 sun shards** — the EXIT portal stays sealed (padlocked)
   until you do — then reach the portal before the flame timer runs out.
4. Wisps patrol the maze and chase you when you come close; a touch costs a
   heart. Lose all hearts, or let the flame die, and the run ends.
5. Clearing a level awards 1–3 stars and a score breakdown (shards, flame to
   spare, hearts and hints unspent, minus steps walked). Chain all five
   levels for an expedition total; your best is remembered locally.

### Levels

| # | Name | Maze | Wisps |
|---|------|------|-------|
| 1 | Ember Gate | 13×9 | 1 |
| 2 | Mossveil Halls | 15×11 | 2 |
| 3 | The Sunken Choir | 17×11 | 2 |
| 4 | Thornspire Deep | 19×13 | 3 |
| 5 | Heart of the Labyrinth | 21×13 | 4 |

Mazes are generated with a seeded recursive-backtracker (plus a few braided
loops for escape routes), so a given seed always builds the same labyrinth.

## Controls

| Input | Action |
|-------|--------|
| `WASD` / arrow keys | Move |
| Mouse click on a tile | Walk there (BFS pathfinding; walls snap to the nearest floor) |
| `Shift` / `Space` | Dash (2.4 s cooldown, shown in the HUD) |
| `H` | Hint light — dotted route to the nearest shard or the exit (3 per level) |
| `P` / `Esc` | Pause |
| `R` | Restart level |
| `M` | Mute |
| `Enter` | Start / next level / retry |
| Touch | On-screen D-pad + dash button appear on touch devices |

The HUD always shows the flame timer, hearts, shards, live score, step count,
dash cooldown, remaining hints, the current objective, and the explored
minimap with player / shard / exit / wisp markers.

## Run it

```sh
node serve.ts          # serves game/ on http://localhost:8080
```

Or just open `game/index.html` in a browser. Deterministic screenshot states:

- `?shot=start&seed=1` — title screen with maze preview
- `?shot=play&seed=1` — mid-run: 2/3 shards, wisps closing in, hint lit
- `?shot=end&seed=1` — victory screen with stars and score breakdown

Build the submission dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Tech notes

- Single-file game (`game/index.html`, ~1,350 lines): seeded RNG, recursive
  backtracker + braiding, BFS for hints / click-to-move / wisp hunting,
  circle-vs-tile collision, particle bursts, floating score text, screen
  shake, lantern light falloff, flickering torches, and procedural WebAudio
  sound effects (pickup, hit, dash, hint, win, lose, footsteps). No external
  fonts, images, or audio files.
- `main.ts` (Node 22, standard library) copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` with the vendored
  `vendor/makefun-game.ts`, which is unmodified.
