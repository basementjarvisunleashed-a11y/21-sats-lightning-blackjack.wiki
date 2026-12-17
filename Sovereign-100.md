# Sovereign 100 — Self-Custody Feature Registry

One of three 100-feature registries (Sovereign + [[Bitcoin Only 100]] + [[Rail Side]] + 30 engine extras = **330 features**). Sovereign is about **owning the stack**: your keys, your node, your rules, no custodial middleman between you and the game you run.

**Audit-corrected status (v18): 79 live / 21 roadmap**, as published on the Pages site. The machine-readable source of truth is `/api/features` on a running instance; the human registry is:
https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FEATURES-100-SOVEREIGN.md

## Themes

- **Self-custody first** — guest play with no account; NIP-07 signer identity so keys stay in your signer, never pasted into a page.
- **Your node, your verification** — Bitcoin Core + Lightning (LND) self-host path; verify blocks, invoices and proofs yourself ([[Self Host Node LND Nostr]]).
- **Provably fair, verifiably** — SHA-256 committed decks, hash-chained hand history, `/api/proof` anyone can check.
- **No dark patterns** — exits never blocked, limits/cool-offs/self-exclusion, fake-sats default, real sats gated ([[Responsible Play]], [[Real Sats Runbook]]).
- **Open source, zero-dependency** — Docker or Python stdlib; read every line that touches money-adjacent logic; MIT-style openness per repo LICENSE.
- **Privacy** — minimal data, local-first free play, PWA/offline; Nostr for portable identity/reputation without a platform account.
- **Sovereign operations** — backups, macaroon hygiene, watchtowers/channel safety, upgrade/rollback discipline (roadmap items are labelled roadmap until shipped and audited).

## How to audit a claim

1. Find the feature in `docs/FEATURES-100-SOVEREIGN.md` and note live vs roadmap.
2. Check `/api/features` on the demo or your instance — statuses must match.
3. Find the code path / test in the repo; run the tests (see `docs/TESTING.md`).
4. If docs, API and code disagree, open an issue with all three links — that is a bug we want.

## Roadmap honesty

21 roadmap items are not failures to hide; they are the published backlog. Prioritise them in Discussions, pick one up in [[Contributing]], and never market a roadmap item as live.

## Links

- Play: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- All features: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FEATURES-100.md
- Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions

---
*[[Home]] · [[Heatmap]] · Next: [[Bitcoin Only 100]]*
