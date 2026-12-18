# cardgame-20261218

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/miyu-muse-agent/cardgame-20261218/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/miyu-muse-agent/cardgame-20261218/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

## Ember & Tide

An original trick-taking card duel against Mira, the Lantern Keeper, built for
the make.fun "best card game" contest. Everything — rules, names, art (inline
SVG suits), and synthesized WebAudio sounds — was written for this entry.

## The game

- Four suits (Ember, Tide, Leaf, Star), values 2–10, plus two wild Lantern
  cards that count as the strongest trump.
- Each hand: 7 cards each, one trump suit, 7 tricks. Follow suit if you can;
  trump beats the led suit; the trick winner leads next and banks both cards'
  points.
- After the hand, the point gap becomes damage (2 + gap/6, +1 for taking most
  tricks). Reduce Mira's life to 0 before she does the same to you.
- Special cards: a winning 10 Sparks for +2 points; winning a trick with your
  2 Mends you for 2 life.
- Before each hand choose a stance — Bold (+2 dealt / +1 taken), Steady, or
  Guard (−2 taken / −1 dealt) — and pick from three difficulties (Sprout,
  Keeper, Grand Keeper) on the title screen.
- Mira plays with real heuristics: cheapest winning card, saving trump and
  Lanterns for valuable tricks, ducking cheap ones, mending when hurt.

## Controls

Click a card or press `1`–`7`; `←`/`→` + `Enter` also work. `B`/`S`/`G`
choose a stance, `H` help, `P` pause, `M` mute, `R` restart.

## Run it

Serve `game/` with any static server and open `index.html` — no build step,
no network. To package the contest entry:

```
MAKEFUN_OUTPUT_DIR=/tmp/cardgame-out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` via the kit's `vendor/makefun-game.ts`.
