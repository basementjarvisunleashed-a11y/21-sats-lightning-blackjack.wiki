# 👁 Spectator Rail — v19

> **Status 2026-12-18:** shipped in [PR #38](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/38), closing [#13](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/13). Health version **19** · registry **340** · 100 spectator features (**84 live / 16 roadmap**, honest) · play sats fake, real sats gated.

[![Play](https://img.shields.io/badge/PLAY-GitHub_Pages-f7931a?style=for-the-badge&logo=github&logoColor=white)](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/) [![Discussions](https://img.shields.io/badge/DISCUSSIONS-join_in-1f6feb?style=for-the-badge&logo=github&logoColor=white)](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions) [![Board](https://img.shields.io/badge/ROADMAP-board-2ea043?style=for-the-badge&logo=github&logoColor=white)](https://github.com/users/basementjarvisunleashed-a11y/projects/2) [![CI](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/actions/workflows/ci.yml/badge.svg)](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/actions/workflows/ci.yml)

## What it is

Watch the table on a **30-second delay** (15s operator floor) with the hole card hidden. **Whitelist redaction** means no shoe order, balances, tokens, or raw pubkeys ever reach the rail, and rail bets show **aggregate-only** — anti-collusion by construction, not by promise.

## Replay

Settled hands **replay** step by step — upcard, hidden hole, seat hands, dealer reveal, settlement — with the proof hash recomputed and a sats-only share card. Guests spectate; invite-only tables hide the rail; a signer only proves replay ownership.

## Rail etiquette

No pressure. Exits open. Do not signal seated players. See [[Responsible-Play]].

## Accessibility

Lobby + table panels with aria-live narration, colour+number totals, and keyboard controls. See [[Frontend-Overhaul]].

## API + proof

- API: `/api/spectator19/*` (see `spectator19.py`)
- Feature ledger: [`docs/FEATURES-100-SPECTATOR.md`](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FEATURES-100-SPECTATOR.md)
- CI: `ci.yml` compiles `spectator19.py` and asserts health `"version": 19` in the Docker smoke job; PR #38 merged with 14/14 checks green.
- Bulletproof audit with honest gaps: [`docs/V19-PROOF-AUDIT.md`](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/V19-PROOF-AUDIT.md)

## Honest gaps

16 of the 100 spectator features are roadmap, not live. Real sats remain gated until the operator funds LND and passes the proof cycle. Next: [roadmap board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) (#14, v20 sovereign operator).

## See also

[[Home]] · [[Counting-Prediction-Engine]] · [[Heatmap]] · [[Bitcoin-and-Lightning]] · [[Rail-Side]] · [[FAQ]]
