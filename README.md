[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) [![rank](https://make.fun/badge/best-card-game-20261218-0000/xingyunze988/purrfect-cafe-card-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) [![reward](https://make.fun/badge/best-card-game-20261218-0000/xingyunze988/purrfect-cafe-card-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

# Purrfect Café — Cat Card Duel

A cozy deck-building card game. Three café cats — Zhima the gentle ragdoll,
Paofu the cream puff, and Shudi the midnight shadow — are waiting to be
befriended. Fill each cat's happiness meter with treats, toys and comforts
before their patience runs out and nap time wins.

## Play

Open `game/index.html` in any desktop or mobile browser. No network, no
dependencies, no build step. Or serve it:

```sh
npm start        # http://localhost:5189
```

## How it plays

- **Your hand** (bottom): 5 cards, 3 energy 🐾 per turn. Cards show cost,
  type (Treat / Toy / Comfort / Magic), rarity (common / rare / epic) and effect.
- **The cat's mood hand** (top): the cat holds 5 face-down mood cards and
  plays 1 each turn — Purring and Hungry boost your Toys/Treats, Distracted
  and Sleepy drain happiness at end of turn, Zoomies knocks a card away.
- **Combo**: chain cards of the same type in one turn for bonus hearts.
- **Comfort** 🛋️ is a shield that blocks happiness dips.
- **Patience** ♥ is the cat's life total in turns — run out and it naps
  (retry the cat with the same deck).
- Befriend a cat, then **draft 1 of 3 reward cards** into your deck. Each
  next cat needs more happiness (60 → 85 → 115) and plays stronger moods.
- Score, 1–3 star rating, best score saved in localStorage, synthesized
  sound effects (mutable), confetti, deck viewer (click the draw pile).
- Keyboard: 1–5 play a card, Space/Enter ends the turn. Fully responsive.

## Tech

Single self-contained HTML file (~66 KB). All art — the three cats, 19 card
illustrations, the café — is inline SVG drawn at runtime; sounds are
WebAudio-synthesized. Zero network requests, works offline. Balance was
verified with a greedy auto-play bot (`?sim=400` in the URL runs 400 simulated
runs and reports win rate / stage-1 clear time). Demo states for screenshots:
`?shot=play|start|reward|win|loss`.

## License

MIT
