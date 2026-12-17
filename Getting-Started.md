# Getting Started

Three ways in, fastest first. All start with **free fake sats** — no account, no deposit, no wallet required.

## 1. Play instantly (GitHub Pages)

Open https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/ — the HGX Arcade lobby. You start with **21,000 free play sats**. Pick a table, place a free-sats bet, play. Guest play needs no sign-up; a Nostr signer (NIP-07) is optional identity, never a requirement to look around.

First-session checklist:

1. Sit at a table; note the committed-deck / provably-fair indicator before the deal.
2. Play a few hands with basic-strategy hints on.
3. Open the counting panel and the [[Heatmap]] — watch true count move as cards leave the shoe.
4. Try multi-hand (1–5 hands) and side bets (perfect pairs, 21+3) with fake sats only.
5. Check your limits in [[Responsible Play]] before you ever consider anything beyond free play.

## 2. Self-host in ~60 seconds

Zero dependencies: Docker, or Python standard library only.

```bash
git clone https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack.git
cd 21-sats-lightning-blackjack
# Docker (recommended): see docs/SELF-HOST.md and docs/DEPLOY.md in the repo
# or run the Python server directly per README quickstart
```

Then verify your instance:

- Lobby loads and free play deals a hand.
- `/api/features` returns the 330-feature registry with live/roadmap status.
- `/api/proof` returns verifiable proof for a finished hand.
- PWA install + offline free play work in your browser.

Full node/Lightning/Nostr wiring: [[Self Host Node LND Nostr]].

## 3. Read before you build

- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs index: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Architecture: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/ARCHITECTURE.md
- API: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/API.md
- Discussions (design in public): https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions

## Rules of the table (summary)

Standard blackjack decisions — hit, stand, double, split, surrender, insurance — with a live basic-strategy hint and deviation signals from the [[Counting Prediction Engine]]. Exact rules, payouts and side-bet tables are in the repo docs and in-game help; if they differ, the code and docs win over this summary.

## Safety defaults

- Fake sats by default; real sats are gated/locked (see [[Real Sats Runbook]]).
- Never paste a seed phrase, private key or macaroon into any website — including this one. NIP-07 signing keeps keys in your signer.
- Set time/loss limits even for free play; habits formed with fake sats carry over.

---
*[[Home]] · Next: [[Counting Prediction Engine]] · Play: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/ · Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md*
