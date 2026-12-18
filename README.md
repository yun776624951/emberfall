# The Tide Keeps the Last Light

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/yun776624951/emberfall/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/yun776624951/emberfall/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original, complete card duel that runs offline in a desktop browser from static files. No network requests, no external assets: all art is inline SVG/CSS/canvas.

At the edge of the salt moon, two keepers deal their memories to the sea. You keep the last lighthouse against the Salt Widow, Keeper of the Unmoored Bell: play Ember, Brine, Bell and Bone cards, read her telegraphed intent, guard with ward, and reduce her vitality to 0 before the tide takes your light.

## Play

Open `game/index.html` in a desktop browser. It plays from the file directly — no server, no build step.

- Click a card to play it. The circled number is its lamp-oil cost; you have 3 oil each vigil (turn) and draw 5 cards.
- The intent line shows exactly what the Widow will do when you end the vigil.
- **Ward** absorbs damage first. Two tides: Gentle (Widow 42 vitality) and Rising (48, harder strikes).
- Keyboard: `1`–`7` play hand cards, `Space`/`Enter` ends the vigil.

## Contents

- `game/index.html` — the whole game (markup, styles, logic, art) in one self-contained file.
- `screenshots/` — real renders: title screen, mid-duel table, victory and defeat screens.
- `main.ts` — Node 22 entrypoint that assembles the entry dossier (`out/dossier.json`) plus copies of `game/` and `screenshots/` into `out/`.

## Run the dossier builder

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18 or later. It writes `out/dossier.json`, `out/game/` and `out/screenshots/`.

## License

MIT — see `LICENSE`.
