# Twin Lanterns — Spot the Difference

[![make.fun competition](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/musefireflyy/best-spot-the-difference-game-20261216-0400/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/musefireflyy/best-spot-the-difference-game-20261216-0400/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

An original spot-the-difference game built for the make.fun bounty
"Make the best spot the difference game". It plays offline in a desktop
browser from its own files — no network requests, no external assets.

Four quiet places, each painted twice in code on canvas: **Harbor Dawn**
(7 differences), **Lantern Market** (9), **Firefly Camp** (10), and
**Rooftop Garden** (9). The twin picture hides small changes — a darkened
lighthouse lamp, a missing owl, a market sign that suddenly reads PIE.

## How to play

- Click either picture where the two differ. Found differences get a
  numbered green ring on both pictures, and the counter shows how many remain.
- A wrong click costs one of your five lanterns and 5 seconds. Lose all
  five, or run out of time, and the scene goes dark.
- **Hint** (H) rings one unfound difference for a few seconds, at −50 points.
- Streaks of correct clicks earn bonus points; finishing a scene pays a
  time-and-lantern bonus and unlocks the next scene.
- Keys: **H** hint, **R** restart scene, **P** pause, **M** mute,
  **Enter** continue.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser. The entry program
`main.ts` (Node 22) copies `game/` and `screenshots/` to the output
directory and writes the dossier:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the whole game: scene painters, input, HUD, sound.
  Every picture is drawn in code; the twin is the same painter with each
  difference switched on, so the two panels can never drift apart.
- `screenshots/` — real renders of the game (cover first).
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged.
- `main.ts` / `serve.ts` — hand-in program and local static server.

MIT licensed — see `LICENSE`.
