# Contributing

Build the arcade you want to play in — honestly, safely, Bitcoin-only. Canonical guide: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/CONTRIBUTING.md
Code of Conduct: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/CODE_OF_CONDUCT.md

## Ways to contribute (no code required)

- **Playtest free play** and report confusion/bugs with steps + version.
- **Audit the math**: check [[Counting Prediction Engine]] / [[Heatmap]] numbers against shoe state; file wrong-number issues with evidence.
- **Audit the registries**: [[Sovereign 100]], [[Bitcoin Only 100]], [[Rail Side]] vs `/api/features` vs code.
- **Docs/Wiki**: fix stale claims, add diagrams, translate, improve accessibility.
- **Design**: original blue-felt/gold/blueberry/arc art, SVG assets, banners — no copied casino art, no user screenshots without consent.
- **Discuss**: prioritise roadmap items in https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions

## Code workflow

1. Fork, branch from `main` (`feat/…`, `fix/…`, `docs/…`).
2. Read README + `docs/ARCHITECTURE.md` + `docs/TESTING.md` first.
3. Small, focused PRs. Tests for engine/money-adjacent logic are mandatory; update feature registry + docs in the same PR when status changes.
4. Never commit secrets (`.env`, seeds, nsec, macaroons, channel backups) — if you do, rotate immediately and tell maintainers.
5. PR description: what, why, screenshots/recordings for UI (your own), test evidence, responsible-play impact, rollback notes.
6. Be kind in review; attack problems, not people.

## Quality bar (award-winning or it waits)

- No blank tabs/sections: every new surface ships with empty-state, loading, error and help content.
- Honest status: live means shipped + tested + in `/api/features`; otherwise roadmap.
- Accessibility: keyboard, screen-reader labels, colour + number (never colour alone), contrast.
- Safety: limits/exits/self-exclusion untouched or improved; no dark patterns, ever.
- Performance/PWA: offline free play keeps working.

## Security contributions

Do not open public issues for exploitable vulnerabilities. Follow `docs/SECURITY.md` / the Security tab private reporting path. No secrets in issues, PRs, Discussions or Wiki — ever.

## Links

- Play: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Issues: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues
- Releases: [[Releases]]

---
*[[Home]] · [[Responsible Play]] · Start: [[Getting Started]]*
