# Heatmap — Live Prediction Grid

The heatmap turns the [[Counting Prediction Engine]] into a picture: colour = probability/EV, updating every card. Green is favourable to the player, red unfavourable, intensity is magnitude. Colour is never the only signal — every cell also carries its number, for accessibility and for honesty.

## The grids

| Grid | Axes | What to learn |
|---|---|---|
| Next-card | Rank × probability | Which ranks the remaining shoe is rich/poor in |
| Dealer bust | Upcard × bust % | Why 5/6 upcards are weak, 10/A strong |
| Dealer final total | Upcard × 17–21/bust | Full outcome distribution, not just bust |
| Hand value / EV | Your total (hard/soft/pair) × dealer upcard | Basic strategy as a landscape; find the close cells |
| True count | Count × edge/EV | How slowly edge actually moves with count |
| Shoe penetration | Cards dealt × decks remaining | Why late-shoe counts mean more (and variance grows) |

## Reading it in 30 seconds

1. Find your hand row and the dealer upcard column — that cell is your decision landscape.
2. Check the next-card grid: is the shoe ten-rich or small-card rich right now?
3. Check dealer-bust for the upcard before doubling/splitting aggressively.
4. Watch true-count + penetration together: a high count early is weaker information than the same count deep in the shoe.
5. If a cell looks "hot", read its number. A 51% cell and a 90% cell can share a colour family; they are not the same bet.

## Common misreads (please don't)

- **"Green means I will win."** No — green means higher expected value over many repetitions. Single hands are variance.
- **"The shoe is due."** Cards have no memory beyond composition; the grid already accounts for composition.
- **Chasing a hot grid with bigger bets after losses.** That is loss-chasing with better graphics. See [[Responsible Play]].
- **Ignoring penetration.** Early-shoe heat is mostly noise.

## Practice drills (free sats)

- Call dealer-bust direction for each upcard before dealing; score yourself over 50 hands.
- Cover the EV grid, make the basic-strategy play, then uncover and find your three closest decisions.
- Track one shoe start-to-finish: screenshot heatmap at 25/50/75% penetration and explain what changed.

## Links

- Play: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- Engine spec: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/COUNTING-PREDICTION-V18.md
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions

---
*[[Home]] · [[Counting Prediction Engine]] · Next: [[Sovereign 100]]*


## v18.1 blind-test validation (2026-12-18, Issue #12 / PR #32)

The heatmap cells were scored blind on holdout shoes (58,500 states) in the v18.1 re-run: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/COUNTING-BLIND-TEST-V18.1.md

- **Rank grid**: multiclass Brier **0.918912** vs constant base rate **0.923077** — the grid's probabilities beat guessing the base rates, by a small, honest margin.
- **Rank x suit grid**: Brier **0.976533**, log loss **3.816656** vs base **3.951244**.
- **Stand-EV cells** move monotonically with shoe composition as they should; the exact-composition P(next ten) behind them scored Brier 0.212406 vs 0.213365 base rate, beating base on 312/400 shoes.
- Every cell still renders its number as text, never colour alone.

Read the margin correctly: the heatmap is calibrated information about composition, not a forecast of the next card. EV/Kelly betting on top of it was **not** validated in this run (flat/ramp/half-Kelly all negative, CIs below zero) — see [[Counting Prediction Engine]] for the full read.
