# 21 Sats Lightning Blackjack — Wiki

**HGX Arcade by HGX Engineering.** Play Bitcoin games. Your keys. Your node.

21 Sats is a free, open-source, Bitcoin-only blackjack arcade: provably-fair committed decks, a live card-counting + prediction engine with a prediction heatmap, a Steam-style lobby, Nostr identity (NIP-07), and a path to self-hosting on your own Bitcoin node + Lightning (LND). Current release: **v18.0.0**.

> Free play uses fake sats (21,000 free play sats on the hosted demo). Real-sats play is gated/locked by design — see [[Real Sats Runbook]] and [[Responsible Play]] before anything else. Nothing here is financial or gambling advice; counting/prediction output is educational and probabilistic, never a guarantee.

## Start here

| Goal | Page |
|---|---|
| Play in 60 seconds | [[Getting Started]] |
| Understand counting + predictions | [[Counting Prediction Engine]] |
| Read the live grid | [[Heatmap]] |
| Sovereign 100 (self-custody) | [[Sovereign 100]] |
| Bitcoin-Only 100 | [[Bitcoin Only 100]] |
| Rail-Side 100 (table/rail) | [[Rail Side]] |
| Run your own node/LND/Nostr | [[Self Host Node LND Nostr]] |
| Real-sats safety gates | [[Real Sats Runbook]] |
| Versions & downloads | [[Releases]] |
| Common questions | [[FAQ]] |
| Limits, help, self-exclusion | [[Responsible Play]] |
| Build with us | [[Contributing]] |

## What is live (v18.0.0)

- **Counting + prediction engine** — Hi-Lo / KO / Omega II / Zen, true count, EV, Kelly, deviation index, insurance and surrender signals, live basic-strategy hint.
- **Live prediction heatmap** — next-card, dealer-bust, hand-value, true-count and shoe-penetration grids.
- **330-feature registry** across Sovereign 100 + Bitcoin-Only 100 + Rail-Side 100 + 30 engine extras; verify at `/api/features` on a running instance. Audit-corrected status is published on the Pages site (e.g. Sovereign 79 live / 21 roadmap, Rail-Side 35 live / 65 roadmap) — the registry, not marketing copy, is the source of truth.
- **Provably fair** — SHA-256 committed decks, hash-chained hand history, verifiable proof (`/api/proof`).
- **Table** — 1–5 multi-hand, five seats, side bets (perfect pairs, 21+3), strategy hints, PWA/offline free play.
- **Identity & rails** — guest play with no account, NIP-07 signer support, Bitcoin node + Lightning design, Nostr.
- **Self-host in ~60 seconds** — Docker or Python standard library, zero dependencies.

## Canonical links

- Play (GitHub Pages): https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- Repository: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs index: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions
- Releases: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/releases
- Issues: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues

## How this Wiki relates to the repo

The Wiki is the guided tour. The repo `docs/` folder is the deep reference (architecture, API, audits, runbooks), the README is the front door, Discussions is where design decisions are debated in public, and Pages is the playable demo. If Wiki and code ever disagree, code + `/api/features` win — please open an issue so we can fix the page.

---
*Next: [[Getting Started]] · Help: [[FAQ]] · Safety first: [[Responsible Play]]*
