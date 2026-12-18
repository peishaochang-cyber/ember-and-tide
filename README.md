# Ember & Tide — a lantern card duel

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/peishaochang-cyber/ember-and-tide/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/peishaochang-cyber/ember-and-tide/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

The Lantern Keeper will not take coin. She will take a game of cards.
You are the ferryman; she guards the crossing. Each of you holds a
24-card deck and 24 life. Every turn you get 3 lantern-light and play
what you can afford: **Ember** burns, **Tide** mends and draws, **Leaf**
guards, **Stone** hits hard and slow. Block soaks damage, then fades
at the start of your turn. The Keeper plays back — she heals when hurt,
turtles behind block at low life, and always takes lethal when she
sees it. Bring her to 0 before she does the same to you.

Built for make.fun's "Make the best card game" bounty:
https://make.fun/bounty/best-card-game-20261218-0000
Original game, art and code; no external assets, no libraries, no
network — every card, portrait and backdrop is drawn with CSS and
typographic glyphs in one file.

## Play

```sh
node serve.ts            # serves game/ on http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser; it plays
offline from its own files. Mouse: click a card to play it, End turn
to pass. Keyboard: 1–7 play a card, Space ends the turn, R restarts.
`?shot=1`–`?shot=4` open the four screenshot scenes: the title screen,
a round-4 table with both hands and life totals on show, the win
screen, and the loss screen.

## Layout

- `game/index.html` — the whole game: 12-card catalog (×2 per deck),
  turn engine, Keeper AI, duel log, title/win/loss screens
- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to
  `/output` and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged
- `screenshots/` — four real browser renders (title, table, win, loss)
- `serve.ts` — tiny static server for local play

## Verify

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts && ls out
```
