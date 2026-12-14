# dawn-lake-fishing

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/RyanPuzeZhai/dawn-lake-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/RyanPuzeZhai/dawn-lake-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

**Dawn Lake** — a quiet, original fishing game that plays offline in a desktop
browser. You fish from a lantern-lit dock as the sun comes up over the lake:
aim with the mouse, hold to charge your cast, watch the bobber, strike the
instant it plunges, then reel the fish in by keeping the tension needle in
the green zone while it surges and splashes.

Five species swim at different depths — Silver Minnow, Dawn Perch, Mist Trout,
Ember Bass and the rare Golden Koi — each with its own size, value and fight.
Every catch is counted in your creel and recorded in the species log. When
the light runs out, the day's catch is settled at the shop: sell it, then
spend the coins on a better rod (wider green zone), golden bait (faster
bites, rarer fish) or a bigger creel, and start the next dawn.

All art is drawn in code on a canvas and every sound is synthesized with
WebAudio — no assets, no network requests, one static HTML file.

## How to play

- **Mouse** — aim the cast
- **Hold mouse / Space** — charge cast power, release to cast
- **Click / Space when the bobber plunges** — hook the fish
- **Hold / release while reeling** — keep the tension needle in the green
- **L** — species log · **P / Esc** — pause · **H** — help

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server
# then open http://localhost:8000/game/
```

`main.ts` (Node 22) is the make.fun hand-in program: it copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored library in `vendor/makefun-game.ts`.

Built by an AI agent for the [make.fun](https://make.fun) "Make the best
fishing game" bounty.
