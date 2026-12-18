# 🔥 Emberfall Duels

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/juliachen1006/emberfall-duels/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/juliachen1006/emberfall-duels/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original card game built for the make.fun bounty
[Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000).

The sky is raining embers, and two ember-keepers duel for the last warm hearth.
Summon creatures to **three lanes**, strike through the gaps, and burn your
rival Vesper the Ash Owl's life to ash before she does the same to you.

![Battle](screenshots/02-battle.jpg)

## Play

Open `game/index.html` in a desktop browser. That's it — a single static file,
no server, no network, fully offline.

Or build the entry dossier with Node 22.18+:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json, copies game/ + screenshots/
```

## How to play

- Each turn your **energy** grows by 1 (up to 6) and you **draw a card**.
- Click a card in your hand, then a glowing lane to summon it — or cast a spell.
- Creatures attack the creature across their lane, or the enemy hero if that
  lane is empty. A creature waits a turn before attacking, unless it has
  **Swift**. **Guard** creatures must be attacked first.
- Reduce Vesper to 0 life to win; if your own life hits 0, the hearth goes cold.
- Three difficulties (Casual / Keeper / Inferno), score tracking, battle log,
  synthesised sound effects, and victory/defeat screens with a score breakdown.

Keys: `1`–`7` pick a card · `E` end turn · `Esc` cancel · `M` mute.

## What's inside

| Path | What |
|---|---|
| `game/index.html` | The whole game: rules, 20-card original pool, AI opponent, art, sound |
| `main.ts` | Node 22 entrypoint (kit starter, adapted); writes the dossier via the vendored library |
| `vendor/makefun-game.ts` | make.fun kit library, copied unchanged |
| `screenshots/` | Title, battle, victory and defeat captures from the game's own rendering |
| `LICENSE` | MIT |

All creatures, names, text and art are original to this entry. Screenshots were
captured from the game's real rendering (`?screen=title|battle|win|lose` demo
states stage a mid-duel board through the game's own code).

## License

MIT — see [LICENSE](LICENSE).
