# Skyline Dash

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/flowair888/skyline-dash/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/flowair888/skyline-dash/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

Chase view over a sunset valley. Thread the golden target rings.

An original flight game that runs entirely in a desktop browser — one static
HTML file, no build step, no assets, no network. Every pixel is drawn on a
canvas and every sound is synthesized with WebAudio, so it works fully offline.

Built for the make.fun bounty
[Make the best flight game](https://make.fun/bounty/best-flight-game-20261220-1200).

## Repository layout

```
main.ts            Node 22 entry point: copies the bundle to the output dir
game/index.html    the playable game (open this in desktop Chrome)
index.html         root redirect to game/index.html
screenshots/       real rendered screenshots of the game
vendor/            (pending) makefun-game.ts, copied verbatim from the kit
```

## Run it

Open `game/index.html` in any current desktop browser (Chrome, Edge, Firefox,
Safari) — double-clicking the file works — or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/game/
```

URL modes:

- `game/index.html?demo` — autopilot flies itself (smoke tests, ambience).
- `game/index.html?shot=1` / `?shot=2` / `?shot=3` — staged, frozen scenes
  for screenshots: (1) target ring ahead over the lit runway with full HUD,
  (2) storm cloud + bird close in with combo and gust warning,
  (3) PERFECT ring thread with particles and level-up message.
  Open each in Chrome at a large window size and screenshot it into
  `screenshots/` (e.g. `shot1-ring-runway.png`).

With Node.js 22 or later, `node main.ts` copies `game/`, `screenshots/`,
`README.md` and `LICENSE` into `out/` (or `$MAKEFUN_OUTPUT_DIR`) and writes a
`dossier.json` describing the bundle. Note: until `vendor/makefun-game.ts` is
copied verbatim from the official make.fun kit and `main.ts` is switched to
the kit starter's `buildDossier` flow, that dossier is a clearly-labelled
placeholder.

## How to play

- **Steer** with the mouse (the aircraft springs after your cursor), touch, or
  WASD / arrow keys. Banking turns your heading.
- **Hold Space or Shift** to boost.
- **Thread golden target rings** — crossing dead centre pays a PERFECT bonus.
- **Gather stars** and **near-miss** storm clouds and birds to build a combo
  multiplier (up to ×7).
- You have **three hearts**. Storm clouds and birds cost one each.
- Every 18 seconds the level rises: the world rushes faster and hazards come
  thicker. **Wind gusts** shove you up or down — a warning flashes first.
- **P / Esc** pauses, **M** mutes. Your best score is kept in `localStorage`.

## What's inside

- Chase view over recognisable terrain: snow-lit mountain ridge, a winding
  river catching the sunset, patchwork fields rushing past, a lit-window city
  on the horizon and a runway ahead with centreline dashes, threshold stripes
  and glowing edge/approach lights — all procedural.
- The aircraft in frame from behind: swept wings, lit canopy, engine glow,
  red/green navigation lights and a strobe, banking with your steering.
- Lit instruments: a compass tape up top (HEADING) and an instrument panel
  with ALTIMETER, AIRSPEED and COMPASS gauges plus digital
  **ALTITUDE (FT) / SPEED (KT) / HEADING (°)** readouts that track the flight.
- Grumpy storm clouds with flickering lightning, flapping birds, ring
  threading with perfect-centre detection, near-miss bonuses, combo decay,
  screen shake, hit flash, floating score text and synthesized sound effects.

## License

MIT — see `LICENSE`.
