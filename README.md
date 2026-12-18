# Emberfall — Lanterns of the Ashen Court

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/yun776624951/emberfall/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/yun776624951/emberfall/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original, complete card duel that runs offline in a desktop browser from static files. No network requests, no external assets: all art is inline SVG/CSS and all sound is synthesized with WebAudio.

You are the Lantern-Bearer. The Ash Warden has snuffed every lantern in the court but yours. Play ember, tide, thorn and star cards, read the Warden's telegraphed intent, trigger suit Resonance, and reduce him to 0 life before your flame goes out.

## Play

Open `game/index.html` in a desktop browser (Chrome recommended). It plays from the file directly — no server, no build step.

- Click a card, or press `1`–`7`, to play it. The gold badge is its lantern (energy) cost.
- Each turn you have 3 lanterns and draw back up to a full hand.
- The intent badge above the Warden shows exactly what he will do when you end your turn (`Space`).
- Playing 3 cards of one suit in a turn triggers **Resonance**: 4 damage to the Warden and you heal 2.
- **Burn** ticks at the start of the burning side's turn; **shield** absorbs damage first.
- Three difficulties: Story (Warden 26 life), Duel (34), Nightmare (42).
- `R` restarts, `M` toggles sound. Add `?seed=<number>` to the URL for a reproducible shuffle.

## Contents

- `game/index.html` — the whole game (markup, styles, logic, art, sound) in one self-contained file.
- `screenshots/` — real renders of the game: title screen, mid-duel table, victory and defeat screens.
- `main.ts` — Node 22 entrypoint that assembles the entry dossier (`out/dossier.json`) plus copies of `game/` and `screenshots/` into `out/`.

## Run the dossier builder

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18 or later (it runs TypeScript directly). It writes `out/dossier.json`, `out/game/` and `out/screenshots/`.

## License

MIT — see `LICENSE`.
