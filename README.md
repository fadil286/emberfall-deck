# Emberfall Deck

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/fadil286/emberfall-deck/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/fadil286/emberfall-deck/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

A roguelike deckbuilder up the Ashen Stair: branching rooms, telegraphed enemy intents, 18 draftable cards, relics, a shop, and the Ashen King at the top.

Choose your path on the room map (battle / elite / rest / shop / event / boss). In battle you have 3 energy, a 5-card hand, draw and discard piles, Block, Strength, Dexterity, Burn and Weakened — and every enemy shows its exact intent before you commit. Win cards, buy at the Cinder Merchant, rest or upgrade, claim relics from elites, and slay the Ashen King on floor 8. Keyboard: 1-5 play a card, E ends the turn; click a foe to aim.

## Play

Open `game/index.html` in a desktop browser. No network, no dependencies,
keyboard and mouse. Screenshots in `screenshots/` are real renders of the
game's own code.

## Entry program

`node main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and
writes `dossier.json` via the vendored make.fun library. Locally:
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

MIT licensed. An original game, built for the make.fun bounty above.
