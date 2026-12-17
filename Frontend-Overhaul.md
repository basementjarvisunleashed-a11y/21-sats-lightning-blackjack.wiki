![21 Sats Lightning Blackjack social preview](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/21-sats-social-preview.png)

> **Wiki menu:** [Home](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki) - [Getting Started](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Getting-Started) - [Counting](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Counting-and-Prediction) - [Heatmap](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Heatmap) - [Responsible Play](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Responsible-Play) - **Frontend Overhaul** - [Discussions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/22) - [Social preview](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/21-sats-social-preview.png)

## Call for frontend contributors - help fix the front end

**Fork it, fix one surface, open a PR.** No build step, no framework, no CDN: Python 3.11+ stdlib serves vanilla HTML/CSS/JS (`index.html` table, `lobby.html`, `play-offline.html`, `website/*` Pages). Run `python3 server.py`, play a fake-sats hand, then pick a mentored good-first issue:

- [#26 Extract design tokens on one surface (pixel-identical)](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/26) - `frontend` `design-system`
- [#27 aria-live announcements + focus-visible for table actions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/27) - `frontend` `accessibility`
- [#28 Heat-map table: safe narrow-screen scrolling](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/28) - `frontend`
- [#29 Lobby empty / loading / error states](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/29) - `frontend` `api-contract`

Comment on the issue to claim it, branch `frontend/<short-name>`, one surface per PR, before/after screenshots at desktop and 375px. Full guide: [docs/FRONTEND-OVERHAUL.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FRONTEND-OVERHAUL.md) and [CONTRIBUTING](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/CONTRIBUTING.md). Ask in [Discussions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions) before a large change.

## Recognition and bounty - honestly

Merged contributors are credited by name/handle in the PR, release notes and a Discussions shout-out, with a real review and mentoring on the slice. The frontend good-first issues above have **no bounty attached and no payment is promised** - please do not start expecting one; if a bounty is ever funded for an issue, its amount and terms will be written on that issue before work begins. Separately, the [bug bounty](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/BUG-BOUNTY.md) publishes sats rates by severity, and is honest that its treasury is **not funded yet**: accepted reports are recorded with the amount owed and payment begins when the treasury is funded. Play sats only in tests and screenshots.

## Architecture, API contracts, design system

- **Surfaces:** table, lobby, offline play, Pages site, extension/Capacitor shells - one `/api/*` contract set, no forked game logic. Game truth is server-side; the frontend renders `/api/state` and sends intents to `/api/action`.
- **Contracts:** integer sats end to end, Bearer session from NIP-07/guest, errors shown and never silently retried, polling today (heat map about every 5s), additive response changes only unless labelled `api-contract`. Reference: [docs/API.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/API.md).
- **Design system:** deep blue felt, gold, blueberry/arc accents, Bitcoin orange only for Bitcoin subjects; semantic CSS tokens, components with focus/disabled/loading/error states, live vs roadmap vs fake-sats said in words not colour alone, WCAG-minded contrast, 44px targets, 320px and 200% zoom. Reference: [docs/DESIGN.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/DESIGN.md).
- **Social preview:** Settings preview PNG = `website/21-sats-social-preview.png` (1280x640) = website `og:image`/`twitter:image`. Regenerate SVG source, Settings upload and Pages copy together or none. Audit: [#11](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/11).

## Backend Bitcoin roadmap continues

Frontend work does not pause the backend. Bitcoin Core + LND + Nostr operator path: [#14 Sovereign operator](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14); rail betting/anti-collusion/replay: [#13 Rail side](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/13). 79 live / 21 roadmap in each feature hundred; real sats gated until LND funded + proof cycle.

## Local stack, versions, platforms

What runs where, Git/website map, all versions v1-v18, and the verified Windows / Apple macOS / Linux / extension release-asset matrix: [docs/LOCAL-STACK.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/LOCAL-STACK.md), [docs/VERSIONS.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/VERSIONS.md), [Releases](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/releases). Honest notes: binaries unsigned (verify SHA-256), iPhone/iPad is PWA/Capacitor with no App Store build published, v1-v9 and v11-v13 are commit/zip only with no release assets.
