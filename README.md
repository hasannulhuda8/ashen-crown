# ASHEN CROWN — Embers of the Void

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/hasannulhuda8/ashen-crown/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/hasannulhuda8/ashen-crown/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

An original roguelike deckbuilder that runs entirely in the browser,
built for the [make.fun bounty](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600).
No network requests, no external assets: every visual is CSS/SVG/canvas
and every sound is synthesized locally with WebAudio.

## The game

The Ashen Monarch burned the world to keep his crown. Climb nine floors
of ash, build a deck from embers, void marks and thorns, and take the
crown from the fire.

- **3 playable classes** with distinct mechanics
  - **Cinder Warden** — Burn stacking, Block and Thorns
  - **Void Oracle** — Void Marks, card draw and control
  - **Bramble Beast** — Poison, multi-hit attacks and sustain
- **Branching map** of combat, elite, treasure, rest, merchant, event
  and boss rooms, generated deterministically from a run seed
- **Turn-based card combat**: energy, draw/discard/exhaust piles, hand,
  enemy intents shown before they act, Block, Strength, Weak,
  Vulnerable, Burn, Poison, Void Marks and Thorns
- **43 distinct cards**, card rewards after combat, upgrades at rest
  sites and from events, deck thinning at the merchant
- **14 relics, 8 potions, 6 events**, elites that drop relics, and a
  final boss with enrage phases and summons
- **Crown Resonance**, the signature meter: one shared gauge, three
  payoffs — the Warden feeds it with Burn and converts every 5 into
  Thorns + Block, the Oracle feeds it with Void Marks and reshapes the
  draw pile, the Beast feeds it with Poison ticks and blooms into
  healing plus a thorn burst
- **Save / continue** via local browser storage — the complete state,
  including mid-combat hand, piles, enemy intents and turn number, is
  autosaved on every change; refreshing mid-enemy-turn resumes the
  enemy queue exactly where it stopped
- Keyboard support: `1`–`9` play cards, `E` end turn, `Esc` cancel

## Run it

Serve the `game/` folder with any static HTTP server and open
`index.html` in a desktop browser, for example:

```sh
python3 -m http.server 8000 --directory game
# then open http://localhost:8000
```

Screenshot scenes are staged deterministically:
`?shot=cover`, `?shot=map`, `?shot=reward`, `?shot=boss` (add `&seed=N`).

## Layout

- `game/index.html` — the whole game (markup, styles, engine, art, audio)
- `screenshots/` — real browser renders of the game
- `main.ts` / `serve.ts` / `vendor/makefun-game.ts` — make.fun kit plumbing

MIT licensed; see `LICENSE`.
