# Lantern Lap Grand Prix

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/liziovoaa/lantern-lap-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/liziovoaa/lantern-lap-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

An entry for the [make.fun](https://make.fun/bounty/best-kart-racer-game-20261222-1600) kart racer bounty.

Dusk over a lantern-festival circuit. Eight karts on the grid, three laps
under strings of glowing lanterns, past food stalls, pine trees, stone
lanterns and two vermilion gates. You are Mimi, the white cat with the red
bead, starting eighth against Bao, Pepper, Taro, Suki, Miso, Juno and Pico —
and every one of them wants the same finish line.

## Racing

- **Pseudo-3D circuit** — hills, S-curves, a hairpin and a long final bend,
  with a live minimap, standings strip, lap counter and best-lap timer.
- **Items from glowing crates** — 🌶 Chili Boost, 🪭 Paper Fan (gusts the
  rival ahead into a spin), 🖤 Ink Slick (dropped behind you), 🔔 Golden
  Bell (shield plus a small boost). Trailing racers draw stronger items.
- **Drift boosts** — hold Shift while steering through a bend, release for
  a boost; hold it longer for the super boost.
- **Rivals with habits** — racing lines, overtaking, crate grabs, slicks
  and fan gusts of their own, with gentle rubber-banding to keep the pack
  honest.
- **All synthesised** — every sprite is drawn in code and every sound
  (engine, countdown, pickups, festival melody) is WebAudio. No assets,
  no network, one HTML file.

## Controls

Plain static files, no dependencies: open `game/index.html` in a desktop
browser, or run `node serve.ts` and visit http://localhost:8080.

- **⬆ / W** accelerate · **⬇ / S** brake · **⬅ ➡ / A D** steer (mouse steers too)
- **Shift** drift · **Space / click** use item
- **P** pause · **M** mute · **R** restart · **Enter** start

First across the line after three laps wins. Good luck — Pepper is quick.
