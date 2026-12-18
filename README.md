# The Sunken Noon — A Duel Beneath the Sun

Descend to a drowned court where noon never ended. You are the last
diver with a lit pearl; Oro, the crowned deep, wants the light back.
Every card is a breath, every chain of one suit a bell rung underwater.

## How a dive plays

- Draw five cards and spend three energy each turn.
- Read Oro's intent before you commit your Ward.
- Chain cards of one suit: Resonance adds piercing damage.
- Burn and poison strike before the counterattack lands.
- Win by bringing Oro to zero before your own light fails.

## Accessibility layer

- Press **L** for the diver's journal of tactical reminders.
- Press **C** to toggle a higher-contrast presentation.
- Press **+** or **−** to scale the interface text.
- Reduced-motion preferences are honoured automatically.
- Preferences persist locally; no account and no network are needed.

The whole game is one offline HTML file: open `game/index.html`
in a desktop browser and play with mouse or keyboard.

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/yun776624951/emberfall/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/yun776624951/emberfall/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original, complete card duel that runs offline in a desktop browser from static files. No network requests, no external assets: all art is inline SVG/CSS/canvas.

The sea swallowed the sun, and its keeper — Oro, the Noon Eater, crowned in living gold — will not give it back. You are the Sun Diver. Play Ember, Tide, Bloom and Halo cards, chain one suit for Resonance bonus damage, read Oro's telegraphed intent, guard with Ward, and bring the god to 0 life before the deep claims your light.

## Play

Open `game/index.html` in a desktop browser. It plays from the file directly — no server, no build step.

- Click a card to cast it. The circled gem is its energy cost; you draw 5 cards and receive 3 energy each turn.
- **Resonance:** every consecutive card of the same suit deals +4 piercing damage.
- The intent panel previews exactly what Oro will do when you end your turn. Ward absorbs damage first; Pierce bypasses it. Burn and Poison strike before Oro attacks.
- Two depths: **DIVER** (Oro 92 life) and **ABYSS** (112 life, harder strikes).
- Keyboard: `1`–`7` cast hand cards, `Space` ends the turn, `H` field guide, `D`/`G` inspect piles, `M` sound.

## Contents

- `game/index.html` — the whole game (markup, styles, logic, art) in one self-contained file.
- `screenshots/` — real renders: title screen, mid-duel with cast cards and hit effects, victory and defeat screens.
- `main.ts` — Node 22 entrypoint that assembles the entry dossier (`out/dossier.json`) plus copies of `game/` and `screenshots/` into `out/`.

## Run the dossier builder

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18 or later. It writes `out/dossier.json`, `out/game/` and `out/screenshots/`.

## License

MIT — see `LICENSE`.
