# Counting Prediction Engine

The v18 headline: a live card-counting + prediction engine that shows its work. It is an **educational, probabilistic** tool — it estimates composition-dependent probabilities from cards already seen. It cannot know future cards, beat variance, or guarantee profit. Anyone promising that is selling something.

## Counting systems

| System | Idea | Best for |
|---|---|---|
| Hi-Lo | Balanced, level-1 (2–6 = +1, 7–9 = 0, 10–A = −1) | Learning, most tables |
| KO | Unbalanced, no true-count conversion needed | Simplicity |
| Omega II | Level-2, finer granularity | Advanced study |
| Zen | Balanced level-2 | Advanced study |

The engine tracks, per shoe: **running count, true count** (running ÷ decks remaining), **decks remaining / shoe penetration**, cards seen by rank, and composition of the remaining shoe.

## Prediction outputs

- **Next-card distribution** — probability each rank comes next, from remaining-shoe composition.
- **Dealer outcomes** — bust probability and final-total distribution by upcard.
- **Hand EV** — expected value of hit / stand / double / split / surrender for your exact hand vs upcard.
- **Basic-strategy hint** — the chart play, live, every decision.
- **Deviation index plays** — where true count changes the correct play vs basic strategy.
- **Insurance signal** — only mathematically interesting at high true counts; the engine shows the threshold instead of a hunch.
- **Kelly sizing** — fractional-Kelly bet sizing from estimated edge and bankroll, with caps. Treat as a risk lesson, not a betting instruction.
- **Risk of ruin / variance** — why even a real edge loses often in the short run.

Visual layer: [[Heatmap]].

## How to use it well

1. Start in free play ([[Getting Started]]); turn hints on.
2. Predict before you peek: call the true-count direction, then check.
3. Compare Hi-Lo vs Omega II on the same shoe — notice where level-2 disagrees.
4. Read the blind-test doc before trusting any number: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/COUNTING-BLIND-TEST-V18.md
5. Deep spec: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/COUNTING-PREDICTION-V18.md

## Honesty rules built into this project

- Predictions are labelled estimates with the shoe state that produced them.
- Audit-corrected feature status lives in `/api/features`; roadmap items are marked roadmap, not live.
- Provably-fair committed decks (SHA-256) mean the shoe order is committed before play and verifiable after — the engine reads seen cards, it does not peek at the deck.
- No martingale, no "due" numbers, no chasing losses. See [[Responsible Play]].

## Verify it yourself

- Play: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Debate the math: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions
- Report a wrong number (with shoe state + screenshot): https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues

---
*[[Home]] · [[Getting Started]] · Next: [[Heatmap]]*


## v18.1 blind-test re-run (2026-12-18, Issue #12 / PR #32)

A fresh holdout re-run of the prediction engine, with the counting system **not** told which cards were coming: **58,500 holdout predictions** across **seven systems**, heatmap cells, and EV/Kelly vs shoe state. Full method, tables and reproducibility notes: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/COUNTING-BLIND-TEST-V18.1.md

Headline takeaways, stated plainly:

- The engine's edge signal is **composition-dependent and small**: it tracks shoe state, it does not foresee cards. Variance still dominates any single session.
- System choice (Hi-Lo vs KO vs Omega II vs Zen and the other systems tested) matters far less than **penetration, rules, and bet spread discipline**.
- EV/Kelly outputs are only as honest as the shoe state fed into them; treat fractional Kelly with caps as a risk limiter, not a profit promise.
- Heatmap cells are a visualization of the same estimates — see [[Heatmap]] for how to read them without fooling yourself.

This supersedes the earlier blind-test numbers linked above. Reproduce it, argue with it in Discussions, and report any wrong number with the shoe state that produced it.


### The numbers

- **Exact composition** P(next ten): Brier **0.212406** vs constant base rate **0.213365**; exact beat base rate on **312/400 shoes**. The gain grows with penetration and is largest at 1 deck, smallest at 6 decks.
- **Seven systems**: running counts matched an independent tag table at all 58,500 states (**0 mismatches**). Fitted TC -> P(ten) Brier: Hi-Opt II 0.212567 (best), Omega II 0.212685, Zen 0.212707, Mentor 0.212769, Hi-Lo 0.212861, Wong Halves 0.212866, KO 0.213089. Every system beats base rate; **none beats exact composition** — a count is a lossy compression of the shoe.
- **Heatmap cells**: rank multiclass Brier 0.918912 vs base 0.923077; rank x suit grid Brier 0.976533, log loss 3.816656 vs 3.951244 base. Every cell renders its number as text, never colour alone.
- **EV/Kelly: not validated, reported straight.** 83,420 hands (no splits/surrender/insurance, a labelled simplification): flat 1u ROI/unit **-1.81%**, ramp **-1.21%**, half-Kelly capped 12u **-1.28%**, all bootstrap 95% CIs below zero. The Kelly edge model (-0.50% + 0.50%/TC) is **not** validated by this simulation; ramp/Kelly only improved ROI per unit wagered vs flat. A splits/surrender/deviation simulation is the follow-up needed to test it fairly.
- Real sats remain gated; nothing here changes that. Counting shifts odds at the margins. It does not beat variance.
