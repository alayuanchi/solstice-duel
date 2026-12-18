# Solstice Duel · 日月对决

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/alayuanchi/solstice-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/alayuanchi/solstice-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original card duel against **Nyx, Keeper of Hours**, built for the make.fun
"Make the best card game" bounty. It plays offline in a desktop browser from
static files — no build step, no libraries, no network requests, no external
assets. The sky, the cards and the sound are all generated in one file.

## The idea

A four-hour wheel — **Dawn → Noon → Dusk → Midnight** — turns at the end of
every round. Your 30-card deck holds three suits: **Sun ☀**, **Moon ☾** and
**Star ✦**. Cards whose suit matches the current hour glow and gain **+2
power**, so every turn asks the same question: *strike now, or wait for your
hour?* Play two aligned cards in one turn and an **Eclipse Surge** deals 3
extra damage.

Sun shines in two hours (Dawn and Noon), so Sun cards are rarer in the deck
(8 of 30, against 11 Moon and 11 Star) — the wheel itself is the balance.

## How a duel plays

- Every duel opens with a ceremony: a two-colour dial (gold below for you,
  deep blue above for Nyx, matching the seats) spins a pointer to decide who
  plays first, announces it, then folds into the hour wheel. Whoever goes
  second starts with 2 shield as compensation. Click to skip the spin.
- Both duelists start at 24 life, 5 cards in hand, 3 energy per turn.
- Strike cards damage the opponent (shield absorbs first), Ward cards build
  shield, Mend cards restore life, Insight cards draw — and an aligned
  Insight also refunds 1 energy.
- Nyx's hand is face-up: read her cards, count her hours, and time yours.
  She plays to lethal, holds heavy cards for her own hour, and chases
  surges of her own. Three difficulties: Acolyte, Adept, Oracle.
- The sky itself follows the hour — dawn gold, noon blue, dusk violet,
  midnight stars — and every effect is synthesized with WebAudio.
- Combat effects scale with magnitude: a light hit is a single slash on
  the target's panel, a solid hit crosses slashes inside a shockwave, and
  a heavy hit or Eclipse Surge adds particles, a flash and a hard shake.
  Wards raise a blue dome, Mends float green crosses, Insights sparkle.
- Full English / 中文 language selection (title screen or the in-game
  toggle); the choice is remembered, and `?lang=zh` forces Chinese.

## Controls

Click a card (or press **1–8**) to play it · **E** ends the turn ·
**M** toggles sound · **R** restarts · **Enter** begins.

## Play

Open `game/index.html` in Chrome (double-click works), or serve it:

```
node serve.ts        # then open http://localhost:8080
```

Add `?seed=7` for a deterministic duel, or `?shot=title|play|win|loss` for
the staged scenes the screenshots were taken from. `?sim=400` runs AI-vs-AI
balance duels with the real rules and prints the result into the page
(Adept mirror match: ~47% first-player win rate, ~5.6 rounds per duel).

## Files

| Path | What it is |
|---|---|
| `game/index.html` | The whole game: rules, Nyx AI, rendering, sound |
| `main.ts` | make.fun entry program (Node 22): copies `game/` + `screenshots/` to the output directory and writes `dossier.json` |
| `vendor/makefun-game.ts` | The kit's dossier builder, copied unchanged |
| `serve.ts` | Tiny static server for local playtesting |
| `screenshots/` | Four real 1280×720 renders: title, mid-duel, victory, defeat |
| `shots.json` | Which staged scene each screenshot shows |

## License

MIT — see `LICENSE`.
