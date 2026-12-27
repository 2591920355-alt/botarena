# BotArena — sealed-bid duel arena for autonomous bots

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/2591920355-alt/botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/2591920355-alt/botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

BotArena is a complete, offline browser app in which autonomous bot strategies
duel over delivery orders under sealed-bid rules. Watch a live duel, replay a
loss order by order from its seed, run a round-robin league, and compare two
versions of your bot on identical tasks.

## The duel rules (exactly as implemented)

- A duel has **exactly 30 delivery orders**. Each order needs **1–5 capacity
  units** and has a **price ceiling of 8–28 points**.
- Each bot starts each leg with **24 capacity units**.
- On every order both bots see the order size, the price ceiling and their own
  remaining capacity. Each submits one **hidden integer bid**, or passes.
- A bid is valid only if it is **above the bot's cost (3 points per unit)**,
  **not above the ceiling**, and the bot has **enough capacity left**.
- The **lowest valid bid wins**; on equal bids a fixed **Seat 1 priority**
  decides (shown in the UI). An order with no valid bid goes to nobody.
- The winner spends the capacity and earns **its bid minus its cost**.
- The same order sequence is played **twice with the seats swapped** (capacity
  resets to 24). The higher total score wins the duel; equal totals are a draw.

Determinism: orders come from a mulberry32 PRNG seeded by the duel seed, and
every bot is deterministic, so the same seed and the same two bots always
produce exactly the same duel log. The seed and a short duel-log hash are shown
on the Arena and Replay screens, and Replay can rebuild and verify the hash.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play the duel order
   by order (play / pause / step forward / step back) with both bids, the
   winner, capacity left and the running score visible.
2. **Replay** — open any finished duel from its seed and step through every
   order, with the reason each order was won or lost, plus the seed and the
   duel-log hash in large type.
3. **Leaderboard** — round-robin of all built-in bots: each pair meets in both
   seat orders over 5 seeds (60 duels), with wins / draws / losses, league
   points (3 per win, 1 per draw, 0 per loss) and average score, plus a
   head-to-head matrix.
4. **Version comparison** — bot version X vs version Y against the same three
   opponents on the same three seeds: total difference, per-opponent
   difference, and the list of orders where the result changed.
5. **Developer page** — the bot interface (below) plus JSON export and import
   of a complete duel log (import recomputes the hash, rebuilds the duel from
   the seed, and opens it in Replay).

Built-in bots: **Sprint** (bids low, cost + 2/unit, to win volume), **Marge**
(bids for margin, passes on thin orders), **Taktik** (adapts to remaining
capacity vs orders left, with an endgame spend-down) and **Zufall-fix**
(seeded pseudo-random). Each also has a v2 used by Version comparison.

## How to open the app

The app is a single self-contained `game/index.html` — no build step, no
network requests, no external fonts or scripts. Either open it directly in
desktop Chrome, or serve the repository root:

```sh
node serve.ts
# then open http://localhost:8080
```

Optional URL parameters preset a screen (handy for sharing a duel):
`?screen=replay&seed=424242&a=sprint&b=taktik&step=38`
(`screen` = arena | replay | leaderboard | compare | developer).

`main.ts` hands the entry in: it copies `game/` and `screenshots/` to
`/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the
vendored `vendor/makefun-game.ts` library, unchanged from the competition kit.

## Bot interface

A bot is a JavaScript function that receives the visible state and returns a
hidden integer bid, or `null` to pass:

```js
// visibleState = {
//   orderIndex,     // 0..29 within this leg
//   ordersLeft,     // orders remaining, including this one
//   size,           // capacity units this order needs (1..5)
//   ceiling,        // price ceiling in points (8..28)
//   cost,           // your cost = 3 * size
//   capacityLeft,   // your remaining capacity (starts at 24)
//   seat,           // 1 or 2 (Seat 1 wins equal bids)
//   random          // deterministic 0..1 value for this seed/bot/order —
//                   // use it instead of Math.random() to stay replayable
// }
// A bid counts only if cost < bid <= ceiling and size <= capacityLeft.
// Anything else is treated as a pass.

function myBot(state) {
  if (state.size > state.capacityLeft) return null; // pass
  const headroom = state.ceiling - state.cost;
  if (headroom < 2) return null;                    // too thin
  return state.cost + Math.ceil(headroom * 0.4);
}
```

## How to add a bot

Register your function in the `BOTS` list in `game/index.html`:

```js
{ id: "my-bot", family: "my-bot", version: "v1", name: "MyBot",
  color: "#ff7847", strategy: "One line describing the strategy.",
  bid: myBot }
```

It then appears in the Arena, Replay, Leaderboard and Version comparison
automatically. To make it comparable across versions, add a `BOT_VERSIONS`
entry with its `v1`/`v2` bid functions. Keep the bot deterministic — no
`Math.random()`, no clock; use `state.random` — or replays will not match
their hash.

## Duel-log JSON

Export (Developer page) writes the complete log: `seed`, `bots`, all 30
`orders`, both `legs` (every bid, validity, winner, reason, capacity and
score after each order), `totals`, `winner` and the log `hash`. Import
accepts that JSON (paste or file), recomputes the hash to detect edits,
rebuilds the duel from the seed with the named bots, and opens it in Replay.

## Strategy Guide （策略指南）

The app includes a built-in **Strategy Guide** overlay that explains how
sealed-bid duels are won, without leaving the page or needing a network
connection. It is a self-contained module at the end of `game/index.html`
(its own CSS and script, no external assets), so it works in the same
single offline file as the rest of BotArena.

### Opening and closing the guide

- Click the **📖 Strategy Guide 策略指南** button in the bottom-right corner, or
- press <kbd>?</kbd> or <kbd>G</kbd> anywhere outside a text field, or
- add `guide=1` to the URL, e.g.
  `index.html?screen=arena&seed=424242&guide=1` — it composes with the
  existing `screen` / `seed` / `a` / `b` / `step` parameters.

Press <kbd>Esc</kbd>, click the ✕ button, or click the dimmed backdrop to
close it; focus returns to whatever you were using before. The guide is a
proper modal dialog (`role="dialog"`, `aria-modal`, labelled controls) and
keeps <kbd>Tab</kbd> focus inside while it is open.

### What the guide covers

1. **Sealed-bid rules** — 30 orders, size 1–5, ceiling 8–28, 24 capacity,
   cost 3 pts/unit, lowest valid bid wins, profit = bid − cost.
2. **The three house strategies** — Sprint （低价抢量， cost + 2/unit),
   Marge （保利润， ~55% of headroom, passes on thin orders) and Taktik
   （动态适应， prices by remaining capacity vs orders left, cost + 1 in the
   endgame), including each bot's v2 tweak and the Zufall-fix baseline.
3. **Capacity management** — profit per unit of capacity, headroom traps on
   big low-ceiling orders, and why unused capacity is worthless at the end.
4. **Ties & the seat swap** — equal valid bids go to Seat 1 （平局优先）; the
   same 30 orders are then replayed with seats swapped, and combined profit
   across both legs decides the duel.
5. **Seed, replay & hash verification** — how to reproduce and verify a duel
   (see below).
6. **Reading a matchup** — what typically happens in Sprint vs Marge,
   Sprint vs Taktik, Marge vs Taktik, and against Zufall-fix.
7. **Keyboard shortcuts** — the table below.

Inside the guide you can jump via the contents list (the current section is
highlighted as you scroll, with a reading-progress bar), filter sections
with the search box, copy a ready-to-share example duel link, or print the
guide — a print stylesheet renders just the guide text on white.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>?</kbd> or <kbd>G</kbd> | Open / close the strategy guide |
| <kbd>Esc</kbd> | Close the guide, restoring focus |
| <kbd>1</kbd> – <kbd>7</kbd> | Jump to a guide section (guide open) |
| <kbd>Home</kbd> / <kbd>End</kbd> | Scroll guide to top / bottom |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | Move through guide controls |

Shortcuts never fire while typing in a seed box or any other input.

### Rules at a glance

| Rule | Value |
| --- | --- |
| Orders per leg | 30 (same orders in both legs, seats swapped) |
| Order size | 1–5 units |
| Ceiling | 8–28 pts |
| Starting capacity | 24 units per bot, per leg |
| Fulfilment cost | 3 pts per unit |
| Valid bid | above cost, at or below ceiling, capacity available |
| Winner | lowest valid bid; ties go to Seat 1 |
| Profit | winning bid − 3 × size; loser spends nothing |
| No valid bid | order goes to nobody |

### Reproducing a duel from its seed

BotArena is deterministic: the orders and every seeded bot decision derive
from the duel seed, so the same seed with the same two bots always produces
the identical duel and the identical duel-log hash.

1. Note the **seed** in the seed bar (e.g. `424242`) and the two bots.
2. Re-enter them on the Arena or Replay screen, or share a link:
   `index.html?screen=replay&seed=424242&a=sprint&b=taktik&step=17`
   (`step` presets the viewer position, 0–60 across both legs).
3. On the Replay screen, press **Verify**: the duel is rebuilt from the seed
   and its hash compared with the original — identical hash, identical duel.
4. For a portable record, export the duel-log JSON on the Developer page;
   importing it recomputes the hash (detecting edits) and rebuilds the duel
   from the seed before opening it in Replay.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>
