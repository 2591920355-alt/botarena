# botarena

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/2591920355-alt/botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/2591920355-alt/botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

BotArena — a replayable duel arena for autonomous delivery bots: two bots (ATLAS vs VEGA) sealed-bid on delivery orders across a 24x16 city grid, route pickups to drop-offs before deadlines, and profit from payout minus bid and driving cost. Four strategies per seat, aggression/reserve tuning, live scoreboard and match log. Fully deterministic: mulberry32 seed-locked order schedule and fixed-tick engine, so the same seed and strategies replay to the identical match hash, verified in-app.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Pick strategies and a seed, press Start match; Simulate to end fast-forwards, Replay (verify) re-runs the identical match and checks the hash.

The game is a single self-contained `game/index.html` (no network requests, no build step).
`main.ts` hands the entry in: it copies `game/` and `screenshots/` to `/output`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored
`vendor/makefun-game.ts` library, unchanged from the competition kit.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>
