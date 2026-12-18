![21 Sats Lightning Blackjack social preview](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/21-sats-social-preview.png)

> **Wiki menu:** [Home](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki) - [Getting Started](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Getting-Started) - [Counting](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Counting-and-Prediction) - [Heatmap](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Heatmap) - [Responsible Play](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Responsible-Play) - **Frontend Overhaul** - [Discussions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/37) - [Social preview](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/21-sats-social-preview.png)

## Frontend fixes shipped - #11 and #26-#29 done (2026-12-18)

The first frontend slices are done. [PR #36](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/36) merged on 2026-12-18 and closed #11, #26, #27, #28, and #29. All five are in **Done** on the [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2/views/1). Announcement: [Discussion #37](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/37). Full write-up: [`docs/FRONTEND-FIXES-2026-12-18.md`](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FRONTEND-FIXES-2026-12-18.md).

Implemented in-house, with no API, game-logic, or money-format change, and no build step, framework, CDN, or hosted font: Python 3.11+ stdlib serves vanilla HTML/CSS/JS (`index.html` table, `lobby.html`, `play-offline.html`, `website/**` Pages). Run `python3 server.py` and play a fake-sats hand.

- ✅ [#26 Extract design tokens on one surface (pixel-identical)](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/26) - semantic lobby design tokens carrying the exact former values; 375 px before/after visually identical apart from the guest name.
- ✅ [#27 aria-live announcements + focus-visible for table actions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/27) - polite, deduplicated announcements (the dealer's hole card is never announced), visible focus, focus handoff across renders and phase changes, HIT / STAND / DOUBLE / SPLIT / SURRENDER order, reduced-motion support; a keyboard-only hand was played through.
- ✅ [#28 Heat-map table: safe narrow-screen scrolling](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/28) - labelled keyboard-scroll region, sticky headers, text values and titles, scroll hint/affordance, preserved scroll; at 320 px and 375 px the document width equals the viewport.
- ✅ [#29 Lobby empty / loading / error states](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/29) - hosted-table loading, empty, error, retry, and populated states via the existing `GET /api/registry/games`; last-good list preserved, retry GET-only, play sats labelled fake, real sats disabled with the reason shown.
- ✅ [#11 v18.1 presentation audit](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/11) - lobby sections back inside `<body>`, one valid document tail.

**Proof:** 186/186 tests pass (`python3 -m unittest discover -s tests -q`), including the new `tests/test_frontend_issues.py`; headless Chromium screenshots covered the lobby, empty/error states, heat map, and keyboard flow at 320 px, 375 px, and desktop widths.

**Frontend contributors are still welcome for the next slices.** Fork it, fix one surface, open a PR: branch `frontend/<short-name>`, one surface per PR, before/after screenshots at 375 px and desktop, no build step, and no money-format change. Questions: [Discussions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions).

## Recognition and bounty - honestly

Merged contributors are credited by name/handle in the PR, release notes and a Discussions shout-out, and listed as credited contributors in README/Wiki. No sats bounty is promised today: real sats are gated until LND funding and a proof cycle are done, so any bounty would be fake sats. If a bounty is funded later, it will be announced with amount and conditions before work starts - never retroactively promised.

## Architecture, API contracts, design system

- **Surfaces:** table, lobby, offline play, Pages site, extension/Capacitor shells - one `/api/*` contract; new surfaces reuse it, never invent money math.
- **Contracts:** integer sats end to end, Bearer session from NIP-07/guest, errors shown and never swallowed, fake/real sats labelled everywhere.
- **Design system:** deep blue felt, gold, blueberry/arc accents, Bitcoin orange only for Bitcoin subjects; semantic CSS tokens, components with hover/focus/disabled/loading/error states, 375px mobile check, dark felt table.
- **Social preview:** Settings preview PNG = `website/21-sats-social-preview.png` (1280x640) = website banner; `og:image` on Pages pages; avatar/banner shared with the operator estate.

## Backend Bitcoin roadmap continues

Frontend work does not pause the backend. Bitcoin Core + LND + Nostr operator path: [#14 Sovereign operator rehearsal](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) (testnet/signet). No real sats until LND funding + a proof cycle - play sats only.

## Local stack, versions, platforms

What runs where, Git/website map, all versions v1-v18, and the verified Windows / Apple macOS / Linux matrix: [`docs/LOCAL-STACK.md`](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/LOCAL-STACK.md).