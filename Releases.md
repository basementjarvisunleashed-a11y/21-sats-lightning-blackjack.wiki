# Releases

All releases: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/releases
Latest: **v18.0.0** — https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/releases/tag/v18.0.0
Release notes in repo: `docs/RELEASE-V18.0.0.md` · Version index: `docs/VERSIONS.md` · Changelog: `docs/CHANGELOG.md`

## v18.0.0 — Counting + Prediction + Heatmap (current)

- Counting + prediction engine: Hi-Lo / KO / Omega II / Zen, true count, EV, Kelly, deviations, insurance/surrender signals ([[Counting Prediction Engine]]).
- Live prediction [[Heatmap]]: next-card, dealer-bust, hand-value, true-count, penetration.
- 330-feature registry with audit-corrected live/roadmap status (`/api/features`).
- HGX Arcade lobby on GitHub Pages, free fake-sats play, PWA/offline.
- Provably-fair committed decks, hash-chained history, `/api/proof`.
- NIP-07 identity, Bitcoin node + Lightning + Nostr self-host path ([[Self Host Node LND Nostr]]).

## Earlier milestones (see VERSIONS.md for the full ladder)

The project iterated publicly through v15–v17 feature-registry releases (Sovereign / Bitcoin-Only / Rail-Side 100s, lobby, Nostr, real-sats runbook) into the v18 engine release. Each release's notes, audits and corrections are kept in `docs/` and debated in Discussions — corrections are published, not buried.

## How to upgrade a self-hosted instance

1. Read the release notes + `docs/CHANGELOG.md` for breaking changes.
2. Back up config/data/channel state; note your current version/tag.
3. Pull the new tag, rebuild (Docker) or restart (Python), run tests (`docs/TESTING.md`).
4. Verify: lobby, free play, `/api/features`, `/api/proof`, limits/self-exclusion.
5. Rollback plan ready before you start; never upgrade a real-sats operator instance without the [[Real Sats Runbook]] gates re-checked.

## Download integrity

Prefer GitHub Releases/tags from the canonical repo above. Verify you are on `basementjarvisunleashed-a11y/21-sats-lightning-blackjack`; ignore mirrors/DMs offering "special builds" — a classic wallet-drainer pattern.

## Links

- Play: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions

---
*[[Home]] · [[Real Sats Runbook]] · Next: [[FAQ]]*


## CI and release proof (2026-12-18)

- CI runs the full suite on a **Python 3.12 / 3.15 matrix** plus a **docker smoke** job (build the pinned Dockerfile, run it, check `/api/health` and in-container `python3 --version`). The Dockerfile now pins **python:3.15-slim** (#18) and release.yml `python-version` is aligned to **3.15**.
- **Release dry run** (`.github/workflows/release-dry-run.yml`, #31): mirrors release.yml artifact names/paths (`binary-*`, `extension-zip`, `merge-multiple: false`) with **upload-artifact v7 -> download-artifact v8** (#17), builds the linux binary on Python 3.15, and verifies the downloaded layout. No tag, no Release. Runs on PRs touching the release path, on main pushes touching it, and via manual dispatch.
- Layout note: a single `binary-*` match flattens into `artifacts/`; per-artifact subdirectories appear only with multiple matches. The real release uploads three `binary-*` artifacts, so the published layout is `artifacts/binary-<os>/...` plus `artifacts/extension-zip/...`.
- Announcement: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/35
