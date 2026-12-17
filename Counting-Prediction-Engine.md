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
