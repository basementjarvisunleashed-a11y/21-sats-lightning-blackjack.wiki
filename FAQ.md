# FAQ

## Is this real-money gambling?
The hosted demo is **free play with fake sats** (21,000 free play sats). Real-sats play is gated/locked by design; see [[Real Sats Runbook]]. Gambling law varies by place — check yours. 18+/legal-age only where applicable.

## Do I need an account, wallet or Bitcoin to play?
No. Guest free play needs nothing. Optional NIP-07 Nostr signer gives portable identity; keys stay in your signer. Never paste a seed phrase/nsec into any site.

## Can the counting/prediction engine guarantee wins?
No. It estimates probabilities/EV from seen cards ([[Counting Prediction Engine]], [[Heatmap]]). Variance dominates short sessions, house edge is real, and side bets usually carry higher edge. Treat it as education.

## How is fairness proven?
SHA-256 committed decks before play, hash-chained hand history after, and `/api/proof` verification on a running instance. Audit the code: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack

## What do 330 features / 79-21 / 35-65 mean?
Three 100-feature registries ([[Sovereign 100]], [[Bitcoin Only 100]], [[Rail Side]]) + 30 engine extras = 330. Audit-corrected live/roadmap splits are published (e.g. Sovereign 79/21, Rail-Side 35/65); `/api/features` is the machine-readable truth. Roadmap ≠ live.

## Can I run my own?
Yes — Docker or Python stdlib, zero dependencies, ~60 seconds for free play. Node/LND/Nostr: [[Self Host Node LND Nostr]].

## Is it Bitcoin-only?
Yes: sats unit, Bitcoin + Lightning rails, no altcoin/token/fiat balance. See [[Bitcoin Only 100]].

## What if play stops being fun?
Stop. Use limits/cool-off/self-exclusion, talk to someone, see [[Responsible Play]] for help lines (Ontario: ConnexOntario 1-866-531-2600; US: 1-800-GAMBLER). Exits are never blocked here.

## Found a bug / wrong number / security issue?
Bugs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues (include version, shoe state, steps, screenshot without secrets). Security: follow `docs/SECURITY.md` / Security tab — do not post exploits or secrets publicly. Ideas: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions

## Where is everything?
Play: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/ · README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md · Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md · Releases: [[Releases]] · Contribute: [[Contributing]]

---
*[[Home]] · [[Releases]] · Next: [[Responsible Play]]*
