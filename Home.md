![21 Sats Lightning Blackjack - HGX Arcade](https://raw.githubusercontent.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/main/assets/banner.svg)

# 21 Sats Lightning Blackjack - Wiki

**HGX Arcade by HGX Engineering.** Play Bitcoin games. Your keys. Your node.

21 Sats is a free, open-source, Bitcoin-only blackjack arcade: provably-fair committed decks, a live card-counting + prediction engine with a prediction heatmap, a Steam-style lobby, Nostr identity (NIP-07/46/55), and a path to self-hosting on your own Bitcoin node + Lightning (LND). Current release: **v19 spectator rail**.

> Free play uses fake sats (21,000 free play sats on the hosted demo). Real-sats play is gated/locked by design - see [[Real Sats Runbook]] and [[Responsible Play]] before anything else. Nothing here is financial or gambling advice; counting/prediction output is educational and probabilistic, never a guarantee.

## Start here

| Goal | Page |
|---|---|
| Play in 60 seconds | [[Getting Started]] |
| Understand counting + predictions | [[Counting Prediction Engine]] |
| Read the live grid | [[Heatmap]] |
| Watch delayed + replay | [[Spectator Rail]] |
| Sovereign 100 (self-custody) | [[Sovereign 100]] |
| Bitcoin-Only 100 | [[Bitcoin Only 100]] |
| Rail-Side 100 (table/rail) | [[Rail Side]] |
| Run your own node/LND/Nostr | [[Self Host Node LND Nostr]] |
| Real-sats safety gates | [[Real Sats Runbook]] |
| Versions & downloads | [[Releases]] |
| Common questions | [[FAQ]] |
| Limits, help, self-exclusion | [[Responsible Play]] |
| Build with us | [[Contributing]] |

## What is live (v19)

- **Counting + prediction engine** - seven systems (Hi-Lo, KO, Omega II, Hi-Opt II, Zen, Mentor, Wong Halves), true count, EV, Kelly, Illustrious 18 deviations, insurance and surrender signals, live basic-strategy hint.
- **Live prediction heatmap** - next-card, dealer-bust, hand-value, true-count and shoe-penetration grids.
- **340-feature registry** across Sovereign 100 + Bitcoin-Only 100 + Rail-Side 100 + 40 extras; verify at `/api/features`. Audit-corrected status is published on the Pages site (e.g. Sovereign 79 live / 21 roadmap, Bitcoin-Only 79/21, Rail-Side 35 live / 65 roadmap) - the registry, not marketing copy, is the source of truth.
- **Provably fair** - SHA-256 committed decks, hash-chained hand history, verifiable proof (`/api/proof`).
- **Table** - 1-5 multi-hand, five seats, side bets (perfect pairs, 21+3), strategy hints, PWA/offline free play.
- **Identity & rails** - guest play with no account, NIP-07/46/55 signer support, Bitcoin node + Lightning design, Nostr.
- **Self-host in ~60 seconds** - Docker or Python standard library, zero dependencies.

## Canonical links

- Play (GitHub Pages): https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- Repository: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs index: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- GitHub checklist (every tab accounted): https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/GITHUB-CHECKLIST.md
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions
- Releases: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/releases
- Issues: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues

## How this Wiki relates to the repo

The Wiki is the guided tour. The repo `docs/` folder is the deep reference, the README is the front door, Discussions is where design is debated in public, and Pages is the playable demo. If Wiki and code ever disagree, code + `/api/features` win - please open an issue so we can fix the page.

---
*Next: [[Getting Started]] - Help: [[FAQ]] - Safety first: [[Responsible Play]]*


## Project status (updated 2026-12-17)

Every GitHub surface is accounted for — nothing is a blank tab:

| Surface | What lives there |
|---|---|
| [Code](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack) | README front door, `docs/` deep reference, `assets/` banner/social art |
| [Issues](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues) | Seed work #11–#15 with acceptance criteria |
| [Pull requests](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pulls) | Dependabot + docs PRs, reviewed for CI/diff/risk before merge |
| [Discussions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions) | Announcements, Q&A, Ideas, Show and tell |
| [Actions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/actions) | CI, CodeQL, Pages, Release workflows |
| [Projects](https://github.com/users/basementjarvisunleashed-a11y/projects/2) | Roadmap & Release Board (Todo / In Progress / Done) |
| [Wiki](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki) | This guided tour |
| [Security](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security) | Private vulnerability reporting, Dependabot, CodeQL, secret scanning |
| [Releases](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/releases) | Versioned downloads |

Latest maintenance: Dependabot action bumps reviewed 2026-12-17 — safe Node-24/CI-exercised majors merged, risky untested majors held with reasons on their PRs. Seed issues #11–#15 each carry a dated status comment; the board reflects Todo/In Progress honestly (nothing marked Done that is not done).

## Frontend overhaul, social preview, local stack (2026-12-17)

![21 Sats social preview](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/21-sats-social-preview.png)

- **Call for frontend contributors:** [[Frontend Overhaul]] - fork/fix good-first issues [#26](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/26)-[#29](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/29), architecture/API contracts/design system in [docs/FRONTEND-OVERHAUL.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FRONTEND-OVERHAUL.md). Recognition in PR/release notes/Discussions; frontend issues carry no bounty and no payment is promised (bug-bounty treasury not yet funded - see [[Frontend Overhaul]]).
- **Social preview:** repo Settings preview uploaded; Pages-hosted copy [21-sats-social-preview.png](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/21-sats-social-preview.png) (1280x640) is the website `og:image`/`twitter:image`. Audit [#11](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/11), announcement [Discussions #22](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/22).
- **Backend Bitcoin roadmap continues:** [#14 Sovereign operator](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14), [#13 Rail side](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/13); real sats gated until LND funded + proof cycle.
- **Local stack / versions / platforms:** [docs/LOCAL-STACK.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/LOCAL-STACK.md) - Git, website, v1-v18, verified Windows/Apple macOS/Linux/extension release assets (7 tagged releases, 9 assets each, unsigned, SHA-256 on release page).


## Frontend fixes shipped (2026-12-18)

Update to the frontend overhaul call above: the first slices are done. [PR #36](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/36) merged on 2026-12-18 and closed [#11](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/11), [#26](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/26), [#27](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/27), [#28](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/28), and [#29](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/29). All five are in **Done** on the [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2/views/1).

- **#26** semantic lobby design tokens (pixel-identical at 375 px)
- **#27** aria-live announcements + visible focus and focus handoff for table actions
- **#28** heat-map narrow-screen scrolling without hiding data
- **#29** lobby loading / empty / error / retry states for the table list
- **#11** presentation audit: lobby sections back inside `<body>`, one valid document tail

Proof: 186/186 tests pass, including the new `tests/test_frontend_issues.py`. Details: [[Frontend Overhaul]], [Discussion #37](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/37), and [`docs/FRONTEND-FIXES-2026-12-18.md`](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FRONTEND-FIXES-2026-12-18.md). Real sats remain gated until LND funding and the proof cycle - play sats only.

## v19 Spectator Rail shipped (2026-12-18)

[![Play](https://img.shields.io/badge/PLAY-GitHub_Pages-f7931a?style=for-the-badge&logo=github&logoColor=white)](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/) [![Spectator Rail v19](https://img.shields.io/badge/SPECTATOR_RAIL-v19-8b5cf6?style=for-the-badge)](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/wiki/Spectator-Rail) [![Discussions](https://img.shields.io/badge/DISCUSSIONS-join_in-1f6feb?style=for-the-badge&logo=github&logoColor=white)](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions) [![Board](https://img.shields.io/badge/ROADMAP-board-2ea043?style=for-the-badge&logo=github&logoColor=white)](https://github.com/users/basementjarvisunleashed-a11y/projects/2)

[PR #38](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/38) merged, closing [#13](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/13): **30-second delayed spectator view** (hole card hidden, whitelist redaction, aggregate-only rail bets), **settled-hand replay** with recomputed proof hash, and rail etiquette. Health version **19**, registry **340**, spectator features **84 live / 16 roadmap** (honest). `ci.yml` now compiles `spectator19.py` and asserts `"version": 19`; PR #38 merged with **14/14 checks green**. Details: [[Spectator Rail]].

**Every menu accounted (v19):** Code/README · Issues (#14 v20 open) · Pull requests (#38 merged) · Agents · Discussions (v19 announcement) · Actions (CI/CodeQL/Pages/Release) · Projects board (#13 + #38 Done) · Wiki (16 pages, incl. Spectator Rail) · Security and quality · Insights · Settings/Pages. **HGX structure:** HGX Arcade (21 Sats; Poker/Roulette/Dice coming-soon, future games slot in here) · HGX Engineering (parent) · Jarvis Estate is a separate project/division on the main profile.


## CodeQL SSRF follow-up (#40 Done, 2026-12-19)

- **Board:** [#40](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/40) is closed by [PR #41](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/41) and is **Done** on the [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2).
- **Guard:** user-influenced outbound fetches route through `_safe_urlopen` / `_assert_public_url` (http/https only; credentialed, onion, and non-global-IP hosts are rejected). Audit: [docs/CODEQL-AUDIT-40.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/CODEQL-AUDIT-40.md).
- **Dismissed false positives:** [code scanning alert 17](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security/code-scanning/17) (`server.py:106`, the single guarded `urlopen`) and [code scanning alert 8](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security/code-scanning/8) (`server.py:5266`, `Request` sent solely via `_safe_urlopen`). CodeQL does not model `_assert_public_url` as a sanitizer. No SSRF alerts remain open.
- **Announcement:** [Discussion #42](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/42).
- **Still open:** 7 high-severity, non-SSRF code scanning alerts on `main` remain for follow-up — see [code scanning](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security/code-scanning).


## CodeQL zero open + v20 rehearsal kit (2026-12-19)

Update to the SSRF follow-up above: the remaining alerts are now closed.

- **Verified 2026-12-19 17:21 EST:** CodeQL code scanning on `main` shows **0 open alerts** (16 closed) — https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security/code-scanning?query=is%3Aopen+branch%3Amain
- **PR #43** — remaining-7 hardening plus the v20 operator rehearsal kit.
- **PR #44** — fixed the actual live DOM-HTML and ReDoS alerts.
- **PR #46** (merged as `323b898`, all 14 checks passed) — TLS 1.2 floor for both Nostr relay sockets, no clear-text table private-key persistence, cookie values allowlist-validated, quote-encoded, always `HttpOnly`/`Secure`/`SameSite=Lax`.
- **Dismissed as documented false positives:** [alert 18](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security/code-scanning/18), [alert 19](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security/code-scanning/19) (cookie/response-splitting guards), and [alert 20](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/security/code-scanning/20) (SSRF public-address guard). Justifications are recorded on each alert.
- No sovereign uncontrolled-command-line alert was open, so no sovereign dismissal was needed.
- **Announcement:** [Discussion #48](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/48).
- **v20 is a simulated operator rehearsal kit** (Bitcoin Core + LND + Nostr, testnet/signet). Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) remains open: the live signet drill still gates real sats.

## Local GUI build at /gui (PR #49 merged, 2026-12-19)

- **Shipped:** [PR #49](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/49) merged to `main` as `570996d` — the local GUI build(`gui.html`) is now served at `GET /gui` and `/gui.html` with the same security headers and CSP as `/`. It mirrors the existing `/api` contract; no server rewrite.
- **Only-way gate unchanged:** real sats run only when the dealer runs their own Bitcoin node (Core RPC verified) plus their own LND (direct REST verified), holding their own keys. The gate re-checks at deal time and stays locked on failure. Play sats stay free; withdrawals are never gated.
- **Verified:** 14/14 PR checks passed; post-merge CI, CodeQL #77, and the release dry run passed on `main`; code scanning shows **0 open alerts** (16 closed).
- **Announcement:** [Discussion #50](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/50).
- **Still open:** issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) — the live signet drill remains the gate before real sats.


## Everywhere audit (PR #51 merged, 2026-12-19)

- **Shipped:** [PR #51](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/51) — everywhere sync: website 350/203/zero-open, v19 badges, honest gaps. Website meta/og + features heading 340 -> 350, security section zero-open + 203/203, stale v20 "remaining 7 / 196" -> zero-open / 203, /gui PR #49 section now in the repo copy, table + lobby badges v18.0 -> v19.0.
- **Verified at audit:** CodeQL code scanning **0 open / 16 closed**; local suite **203/203 OK**; registry **350** (this supersedes the 340-feature line above); health version **19**, release **19.0.0**; only open issue at audit start was [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) (live signet drill), no open PRs.
- **Only-way gate unchanged:** real sats run only when the dealer runs their own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally — no exceptions; exits are never gated. Play sats are fake; real sats remain gated until #14 and the proof cycle are done.
- **Announcement:** [Discussion #52](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/52)
- **Audit doc:** [docs/AUDIT-2026-12-19-EVERYWHERE.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/AUDIT-2026-12-19-EVERYWHERE.md)
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #51 recorded in Done.
- **Honest gaps (no perfect claim):** Genesis/Acer stack was down at audit (live /gui not verified until the manual stack start); #14 signet drill still open and LND unfunded at last report; history purge pending authenticated force-push (key rotated, removed from HEAD); binaries unsigned; physical iPhone/controller/Deck tap-through still owed; ruleset protect-main blocked on GitHub sudo confirmation; spectator/rail/sovereign/bitcoin-only slices remain labelled roadmap, not live.


## /gui Wallet tab + responsible play (PR #53 merged, 2026-12-19)

- **Shipped:** [PR #53](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/53) (merged as `0213e1b`, 10 checks passed) adds a fourth `/gui` tab — **Wallet** — beside Play, Spectator rail, and Registry. It closes [#27](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/27) (aria-live announcements).
- **Wallet:** faucet (`POST /api/faucet`, free play sats, honest *not available on this server* fallback), ledger (`GET /api/history`, last 30 entries), and withdraw (`POST /api/withdraw`, bolt11 invoice + confirm step). **Exits are never gated** — no playthrough, wagering requirement, or lock-in; a server refusal is shown verbatim.
- **Deposits stay locked** behind an honest gate — no deposit address is shown while real sats are gated. Real sats remain gated (`real_sats_allowed: false`); demo mode stays labelled as demo and game truth stays server-side.
- **Responsible play:** footer panel with Canada / US / worldwide helplines, a crisis line, and protections in force (19+, per-account loss limit, self-exclusion, session reminders, reality checks), plus links to `/blackjack`, `/blackjack/solo`, `/blackjack/lobby`, and `/blackjack/offline`. See [[Responsible Play]].
- **Accessibility:** skip link, high-contrast mode, `forced-colors` support, `theme-color` `#082744`, polite live region for results and balance, keyboard play (**h** hit · **s** stand · **d** double · **p** split), and reduced-motion respect.
- **Verified (from the PR):** local suite **205/205**, `/gui` smoke **200**, health **v19**. This section does not claim a live deployment.
- **Announcement:** [Discussion #54](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/54).
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #53 and #27 in Done; [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) (v20 sovereign operator) stays open in Todo.


## Unsloth GUI handshake — standing protocol (PR #56 merged, 2026-12-19)

- **Shipped:** [PR #56](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/56) — the local LLM makes the GUI; Jarvis does the handshake, every time.
- **Protocol:** fetch from the Acer Unsloth sandbox, verify against `main` (no merge if not newer — no regressions), fix integration bugs, PR + merge after all checks, publish website/GitHub/Discussions/Wiki/board, deploy Genesis, report proof + honest gaps. Full text: [docs/UNSLOTH-GUI-HANDSHAKE.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/UNSLOTH-GUI-HANDSHAKE.md)
- **Website (GitHub Pages):** [Unsloth GUI handshake section](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#unsloth-gui-handshake) — verified live 2026-12-19.
- **Announcement:** [Discussion #57](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/57)
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #56 in Done.
- **Only-way gate unchanged:** real sats run only when the dealer runs their own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally — absolutely no exceptions; exits never gated. Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) (live signet drill) still gates real sats.

## Unsloth 24/7 status sync — Jarvis fetches the profile (PR #58 merged, 2026-12-19)
- **Shipped:** [PR #58](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/58) merged into `main` (`eca9b46`); checks passed.
- **Profile:** `STATUS.json` is the single machine-readable profile (schema `hgx.unsloth-status/v1`) Jarvis fetches to know what is live, what is gated, and what needs a human decision.
- **Decision gates:** [docs/OPERATOR_DECISIONS.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/OPERATOR_DECISIONS.md) — D-001 mainnet real-sats enablement (default OFF), D-002 live table limits, D-003 model licence/weights release, D-004 hosting + domain, D-005 Unsloth training data consent, D-006 payout/treasury keys.
- **Website (GitHub Pages):** [Unsloth 24/7 status sync section](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/) — verified live 2026-12-19.
- **Announcement:** [Discussion #59](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/59).
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #58 in Done (22).
- **Only-way gate unchanged:** real sats stay gated off (D-001 default OFF); play sats are free. Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) stays in Todo.


## STATUS.json live on main (PR #60 merged, 2026-12-20)
- **Shipped:** [PR #60](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/60) merged as `53f1b83` (10 checks passed) — sync docs reconciled everywhere after repo-root `STATUS.json` went live on `main` at `0f6fa3f`.
- **Status:** state `idle`, schema `unsloth-status-file/1`, valid via `tools/unsloth_status.py validate`; the sandbox canonical file matched `main` (CRLF-normalized) — decision **NO-CHANGE**, no duplicate file created.
- **Canonical vs mirror:** the sandbox `STATUS.json` is the canonical merge signal; the repo-root copy is the published mirror. The `0f6fa3f` direct push is recorded honestly; future STATUS changes go via PR.
- **Website (GitHub Pages):** [Unsloth 24/7 status sync section](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#unsloth-status-sync) verified live 2026-12-20 — shows STATUS.json live since 2026-12-20, state `idle`.
- **Announcement:** [Discussions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions) (Announcements).
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #60 in **Done** (23).
- **Proof (from the PR):** STATUS.json validate OK; `test_unsloth_status` + `test_gui_handover_manifest` 13/13 OK; secret scan clean.
- **Only-way gate unchanged:** real sats run only when the dealer runs their own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated. Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) still gates real sats; play sats are free.


## Full house audit MEDIUM/LOW findings fixed (PR #62 merged, 2026-12-20)
- **Shipped:** [PR #62](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/62) merged to `main` as `f07ee11`; 10 checks passed.
- **Audit:** Unsloth full house audit `ready_for_handover` 2026-12-20T16:36:29Z, verified by Jarvis Acer fetch. **HIGH: none.**
- **Fixed:** M2 website `/gui` link (nav + hero + section); M1 Windows test teardown flake (`ignore_cleanup_errors`); L1 tablist arrow keys / roving tabindex; L2 table code in `sessionStorage` + URL strip; L3 offline copy; L5 `aria-keyshortcuts`. M3 mirror drift noted — repo `gui.html` is the source of truth.
- **Proof (from the PR):** 219/219 tests locally.
- **Website (GitHub Pages):** verified live with “Full house audit — 2026-12-20”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- **Announcement:** [Discussion #64](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/64)
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #62 in Done (24).
- **Only-way gate unchanged:** real sats run only when the dealer runs their own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, no exceptions; exits never gated.


## Issue #14 signet drill runbook live (PR #63 + #65 merged, 2026-12-20)
- **Shipped:** [PR #63](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/63) merged as `55657e1` (checks 10/10 green) — exact signet drill runbook/checklist at [docs/ISSUE14-SIGNET-DRILL-RUNBOOK.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/ISSUE14-SIGNET-DRILL-RUNBOOK.md): signet only, hard abort conditions, throwaway Core + LND A/B/C, 2,100 signet-sat payments both ways, least-privilege macaroon, watchtower, kill switch, zero-drift reconciliation, SCB restore to node C, evidence template.
- **Published everywhere:** [PR #65](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/65) merged as `1f93c63` — README, CHANGELOG, DISCUSSIONS seed, STATUS.json, website/Pages, Wiki, and board.
- **Website (GitHub Pages):** verified live with “Issue #14 signet drill runbook — merged PR #63 (55657e1)”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#issue14-signet-runbook
- **Announcement:** [Discussion #66](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/66)
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #63 + PR #65 in Done (26); Issue #14 stays open in Todo.
- **Honest gate:** drill not run yet, Issue #14 stays open, real sats LOCKED. Only way real sats run: dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated.


## Epic Dec 20 update — local Qwen/Unsloth buildout (PR #67 merged, 2026-12-20)
- **Shipped:** [PR #67](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/67) merged to `main` as `1599398`, 10 checks passed — *docs: epic Dec 20 update — local Qwen4/Unsloth buildout, current truth everywhere.*
- **Local model pipeline:** serving Qwen4-35B-A3B-GGUF (Q4_K_M) via `llama-server` on `:8080`, OpenAI-compatible `/v1`; fine-tuning with Unsloth QLoRA on Qwen3.5-4B, `train_local_llm.py` CPU-safe and dry-run by default. Jarvis (cloud) plans/audits/gates, Qwen (local) drafts, branch + PR + human review before anything lands — no unattended merges.
- **Current truth:** v19.0.0-beta (Spectator Rail), feature registry **350** live features (supersedes the 340 figure in the older "What is live" list above), health/schema v19.
- **Published everywhere:** [Discussion #68](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/68) (pinned announcement), this Wiki section, repo About (350-feature registry — *Local Qwen builds it*), [profile + pins](https://github.com/basementjarvisunleashed-a11y) (21 Sats first, Jarvis Estate second), [board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) (PR #67 in Done: 27), and [Pages](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/) epic section — verified live 2026-12-20.
- **Honest gate:** Issue #14 stays open, signet drill not run yet, real sats LOCKED. Play sats now; real sats gated. Your keys, your node, your arcade.


## GUI link contrast fixed — gold anchor rule (PR #69 merged, 2026-12-20)

- **Shipped:** [PR #69](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/69) merged to `main` as `7b9570e`, all **10 checks passed** — the GUI's only stylesheet now styles anchors.
- **The failure:** local Qwen's live-rendering proof found links inherited the browser default `#0000ee` (visited `#551a8b`) on the near-black casino felt — **≈1.5:1 contrast**. Exit/overlay links ("Back to home", "Signet guide", "Responsible play", "View source (AGPL)") were effectively invisible. A responsible-play exit you can't see isn't an exit.
- **The fix:** 4 lines of CSS — gold anchors (`#ffd75e`, visited `#f2c94c`), hover/focus inverts to ink-on-gold. Gold on felt **5.97–9.14:1 (WCAG AA)**, visited **5.09–7.80:1 (AA)**, hover/focus **10.33–15.84:1 (AAA)**. Regression test `tests/unit/test_gui_link_contrast.py` pins the gold rule and bans default-blue anchors.
- **Announcement:** [Discussion #70](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/70) (Announcements; accessibility / frontend / responsible-play).
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #69 in **Done (28)**; Todo stays #14 only.
- **Honest gaps:** post-fix live re-measure not run (ratios computed, not re-measured in-browser); full local suite not run — CI's 10 green checks are the proof. Next live GUI render should re-measure.
- **Honest gate:** real sats stay **LOCKED**; exits (self-exclusion, limits, responsible play) are never gated — and now never invisible. Play sats now; real sats gated. Local Qwen builds it.


## Betting lockdown — integer side stakes, exact escrow/RTP (PR #71 merged, 2026-12-20)
- **Shipped:** [PR #71](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/71) merged to `main` as `e62bfb6`, all **10 checks passed** — betting lockdown pass by local Qwen4-35B-A3B in Unsloth, fetched read-only from the Acer sandbox and hash-verified by Jarvis.
- **The critical bug:** `gui.html` sent `side_pairs`/`side_21_3` as JSON booleans; the server's `_validate_side` rejects all bools, so side-bet deals failed.
- **The fix:** integer side stakes **21–2,100 sats** (`sideStake`), main bet clamped to the table tier **21–21,000**, exact escrow preview (3:2 floored, server profit = `bet*3//2`) updating immediately on chip/toggle, paytables on the toggles with exact 6-deck RTP labelled (**Perfect Pairs 93.89% / 21+3 95.38%**), demo side-bet settlement parity, balance delta, guest session summary.
- **Proof:** live HTTP on Acer — deal with sides ON **200**, escrow ledger **-100/-21/-21 = 142** exact and hash-chained, bool / 2101 / bet-5 honest **400**s, withdrawals not gated, `real_sats_allowed: false`; new tests **24/24**, full suite **244/244** locally; GUI loads with zero console errors.
- **Announcement:** [Discussion #72](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/72)
- **Website (GitHub Pages):** live with “Betting lockdown — side-bet bug fixed, exact escrow + RTP”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) (Done)
- **Honest gap:** Playwright browser deal screenshots not captured (live table phase done) — HTTP proof + green CI are the evidence.
- **Honest gate:** real sats stay **LOCKED** — only way in is the dealer's own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits are never gated.


## Mirror cleanup — single source of truth for gui.html (PR #73 + #74 merged, 2026-12-20)
- **Shipped:** [PR #73](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/73) merged `5795a08`, checks 10/10 green — pass 2 of the local-Qwen queue. The stale sandbox mirror `21-sats-gui/gui.html` (44,775 B, Dec 19, pre-dating the contrast + betting-lockdown fixes) is deleted; repo `gui.html` is the single source of truth and the handshake + status-sync docs fetch only that copy. Historical CHANGELOG mirror line kept. Docs-only, no code change.
- **Published everywhere in-repo:** [PR #74](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/74) merged `ec60b48` — CHANGELOG, DISCUSSIONS seed, README ship chain/main head, website #mirror-cleanup section.
- **Announcement:** [Discussion #75](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/75) (Announcements; documentation / frontend).
- **Website (GitHub Pages):** live with “Mirror cleanup — single source of truth”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#mirror-cleanup
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) (PR #73 + #74 in Done).
- **Honest gate:** real sats stay **LOCKED** — only way in is the dealer's own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated. Issue #14 signet drill still not run.


## Frontend polish — Deal dead-end fixed (PR #78 + #79 merged, 2026-12-20)
- **Shipped:** [PR #78](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/78) merged `ca448d3` — Pass 5 frontend polish: Deal dead-end fix, with contrast/keyboard/empty-state evidence; **269 tests**.
- **Published everywhere in-repo:** [PR #79](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/79) merged `0437b96`, checks **10/10** — README ship chain/main head, CHANGELOG, DISCUSSIONS seed, website `#frontend-polish` section, GUI handover Pass 3–5 + queue, and STATUS idle. Pass 3 recorded the Genesis table proof; Pass 4 recorded signet preflight blockers.
- **Website (GitHub Pages):** live with “Frontend polish — Deal dead-end fixed”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#frontend-polish (deployed 2026-12-20 5:23 PM EST).
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #78 and PR #79 in **Done** (33).
- **Honest gate:** Pass 4 was signet preflight blockers only — the drill was not run, Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) stays open, no mainnet, and real sats stay **LOCKED**. The only way real sats run is the dealer's own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally; exits are never gated.

- **Announcement:** [Discussion #80](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/80) (Announcements; documentation / frontend).


## STATUS idle — Pass 5 complete (PR #81 + #82 merged, 2026-12-20)
- **Shipped:** [PR #81](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/81) merged `3075c9f`, checks **10/10** green — `STATUS.json` flipped `ready_for_handover` -> `idle`; the local-Qwen queue is idle after Pass 5 frontend polish ([PR #78](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/78), `ca448d3`).
- **Published everywhere in-repo:** [PR #82](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/82) merged `3e1c2c7`, checks **10/10** — CHANGELOG entry, DISCUSSIONS seed, README head/ship-chain, website `#status-idle-pass5` section.
- **Proof:** suite **269 passed** on the Acer; Playwright escrow **142 exact, 0 console errors**.
- **Announcement:** [Discussion #83](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/83) (Announcements, documentation/frontend).
- **Website (GitHub Pages):** verified live with “STATUS idle — Pass 5 complete” (deployed 5:34 PM EST): https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#status-idle-pass5
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #81 + #82 in Done (35), description/README/status updated.
- **Honest gates:** Genesis stack down (Docker/Tor, onion unreachable, table proven natively); signet live drill not run, Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) open, no mainnet.
- **Honest gate:** real sats stay **LOCKED** — only way in is the dealer's own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated.


## Signet drill readiness (PR #84 + #85 merged, 2026-12-20)
- **Shipped:** [PR #84](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/84) merged as `331f88a`, checks 10/10 green — Pass 4 live on the Acer: Tor 9050 up, Bitcoin Core v31 signet Tor-only (`chain: signet`, 10 peers all via Tor, headers pre-sync, ~79% IBD), LND 0.21.8-beta a/b/c staged, not started, no funding, 2 deviations recorded.
- **Published everywhere in-repo:** [PR #85](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/85) merged — README, CHANGELOG, STATUS, DISCUSSIONS seed, docs index/checklist, and the website signet section.
- **Runbook fixed:** `listen=1`, `onlynet=onion`, ZMQ moved off the Core onion bind 38334 to 38336/38337 (deviation 1 resolved); orphan 38334 listener to verify before Phase 2. Docs: [docs/SIGNET-DRILL-PREFLIGHT-2026-12-20.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/SIGNET-DRILL-PREFLIGHT-2026-12-20.md), [docs/ISSUE14-SIGNET-DRILL-RUNBOOK.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/ISSUE14-SIGNET-DRILL-RUNBOOK.md).
- **Announcement:** [Discussion #86](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/86)
- **Website (GitHub Pages):** verified live with “Signet drill readiness — PR #84 merged”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#signet-tor-ready
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #84 + #85 in Done; Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) stays in Todo.
- **Honest gates:** signet IBD not complete (~79%), LND staged not started, live drill not run yet — Issue #14 stays open until IBD completes and the drill passes.
- **Honest gate:** real sats stay **LOCKED** — only way in is the dealer's own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, no exceptions. Play sats are free; exits are never gated.


## Signet Phase 2 watch (PR #87 + #88 merged, 2026-12-20)
- **Shipped:** [PR #87](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/87) (`cb4892e`, checks 10/10 green) — Pass 4 Phase 2 watch fetched read-only from the Acer Unsloth sandbox, SHA-256 verified identical; `STATUS.json` validates OK, state **blocked**.
- **Published everywhere in-repo:** [PR #88](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/88) (`4c58c1e`, 14 files).
- **Verdict: NOT synced yet** — Core signet IBD at **219,030/336,092 blocks (19.0%) @ 2026-12-21T00:11:11Z**, ~3,288 blocks/min Tor-only, ETA ~00:47 UTC ±10; 10/10 peers onion via Tor. Deviation 2 closed: 38334 is Core's own onion bind port, not an orphan.
- **Announcement:** [Discussion #89](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/89)
- **Website (GitHub Pages):** verified live with “Signet Phase 2 watch — PR #87 merged”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#signet-phase2-watch
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #87 + #88 in Done.
- **Honest gates:** LND A/B/C commands prepared for the operator only; no seeds/passwords created, no mainnet, no funding. Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) stays open until IBD=false, blocks==headers, and the live drill evidence lands.
- **Honest gate:** real sats stay **LOCKED** — only way in is the dealer's own Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated.


## Signet Core SYNCED — PR #91 + #92 merged (2026-12-21)

Signet Phase 2 is synced and published. PR #91 (`d70cd3f`, checks 10/10 green) reconciles #90 onto current main: Core signet IBD is **COMPLETE @ 2026-12-21T01:25:20Z — blocks=336,099=headers, `initialblockdownload=false`, `verificationprogress=1.0`**, uptime 2h27m, 10/10 onion peers via Tor. PR #92 (`02871d1`, checks 10/10) publishes it everywhere in-repo (6 files).

**Verdict: SYNCED** — IBD watch 97.68% (`01:10:39Z`) -> 98.95% (`01:20:10Z`) -> 100% (`01:25:20Z`). LND A/B pre-flight is verified (not started): lnd/lncli v0.21.8-beta, lnd-a/lnd-b configs staged, ports free, no LND running, no seeds/passwords created, no mainnet, no funding. Operator action next (HgX keyboard only): doc sec 4 lnd start + lncli create, seed/password typed at prompt only. Issue #14 stays open until live drill proof lands.

Published to Discussions (announcement #94), Wiki Home (this section), the Projects board (Done), and GitHub Pages: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#signet-synced

Real sats LOCKED: only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated.


## HgX keyboard handover — PR #95 + #97 merged (2026-12-20)

The operator step is staged verbatim. [PR #95](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/95) merged `8cefe75`, checks 10/10 green (PR #93 same evidence, closed unmerged — branch predated #91/#92). Sec 8 of `docs/SIGNET-DRILL-EVIDENCE-2026-12-21.md`: start LND A/B on signet (loopback REST 8080/8081, `--noseedbackup` — never pass `--noseedbackup` to `lncli create`), `lncli create` with operator-typed seed/password only (never pasted, never in GitHub), then `getinfo` + `tb1`/`lntbs` gates. Sec 8.4/9: faucet plan — target ≥300k sats to node A, record txid + amount on [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14); never substitute mainnet/testnet3/Mutinynet. Stale STATUS gaps corrected (signet Core SYNCED, #91).

Published everywhere: [PR #97](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/97) in-repo publish merged `d606b03` (checks 10/10) — README, CHANGELOG, DISCUSSIONS seed, docs index/current truth, website `#signet-handover`, STATUS pointer 93→95; [Discussion #99](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/99); Wiki Home (this section); [board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) Done 43, #14 Todo; [Pages live](https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#signet-handover).

Honest gate: no LND started, no seeds/passwords, no mainnet, no funding. Real sats **LOCKED**; Issue #14 open. Next: HgX keyboard — LND A/B create + getinfo/tb1 gates, faucet ≥300k sats, record txid + amount on #14.


## Seamless pipeline — PR #98 + #100 merged (2026-12-20)

One loop, one check. [PR #98](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/98) merged and [PR #100](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/100) published it in-repo (`07c86a0`, README head `b8b7504`, ship chain #96/#97/#98). Local Qwen builds on the laptop 24/7 and maintains `STATUS.json`; Jarvis polls every 15 minutes (silent on no-change), verifies hash vs main, merges only green PRs, publishes Discussions/Wiki/board/website, deploys Genesis hash-verified, and reports proof plus honest gaps. `tools/seamless_pipeline.py` covers laptop, GitHub, website anchor/law/footer, Genesis hash, and secret scan in one command, and generates the publish checklist so no surface is hand-copied or forgotten. Main moved under a branch? Reconcile onto current main, never force-push.

- **Doc:** [docs/SEAMLESS-PIPELINE.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/SEAMLESS-PIPELINE.md)
- **Announcement:** [Discussion #102](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/102)
- **Website (GitHub Pages):** verified live with “Seamless pipeline — laptop to GitHub to website to Genesis”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#seamless-pipeline
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated. Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) stays open.


## STATUS idle ack — PR #101 + #103 merged (2026-12-20)
Local Qwen is idle and in sync. [PR #101](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/101) (merged `9377463`, checks 10/10) reconciled the STATUS idle ack from conflicted PR #96 onto main `07c86a0`; #96 closed superseded, no content lost. Signet evidence preserved: Core SYNCED 336,099/336,099, `initialblockdownload=false`; LND A/B operator-only, not started.
- **Published everywhere in-repo:** [PR #103](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/103) (merged `3f1ad38`) — README head + ship chain, CHANGELOG, DISCUSSIONS seed, website `#status-idle-ack` section.
- **Announcement:** [Discussion #104](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/104)
- **Website (GitHub Pages):** verified live with “STATUS idle ack — PR #101 merged (reconciles #96)”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#status-idle-ack
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #101 + PR #103 in Done (Done 47 · Todo 1 = Issue #14 · In Progress 0).
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, no exceptions. Issue [#14](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/14) stays open until live drill proof. Play sats fake, exits never gated.


## Dependabot CI bumps — #105/#106 merged, #107/#108 pending owner merge (PR #109, 2026-12-21)
Dependabot PR [#105](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/105) (`docker/build-push-action` 6→7, merged `250854a`) and [#106](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/106) (`actions/upload-pages-artifact` 3→5, merged `e338c33`) are in, checks green. [#107](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/107) (`docker/setup-buildx-action` 3→4) and [#108](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/108) (`actions/deploy-pages` 4→5) are green/clean but still open: GitHub refused the App merge (403, no workflows permission for workflow files), so the owner merge in the GitHub UI is the remaining step — not claimed done.
- **Published everywhere in-repo:** [PR #109](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/109) (merged) — README, CHANGELOG, DISCUSSIONS seed, and the website section.
- **Announcement:** [Discussion #111](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/111)
- **Website (GitHub Pages):** verified live with “Dependabot CI bumps — #105/#106 merged, #107/#108 pending”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#dependabot-ci-bumps
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — #105/#106/#109 in Done (50); #107/#108 in Todo (3, with Issue #14) pending owner merge; In Progress 0.
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated.

## Seamless handshake v2 — PR #110 + #112 merged (2026-12-21)

HgX never intervenes in routine passes again. [PR #110](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/110) (merged `beb59b9`, checks 10/10, 261/261 tests) upgrades `tools/seamless_pipeline.py`: both STATUS files must mirror identical (newest wins), a working checkpoint older than 2h is STALE and surfaces once (the 12.5h audit stall would have caught at 2h), and the auto-handshake plan merges green PRs, reconciles conflicts, fixes red, waits on pending — stopping only at the approval card, seeds/passwords, or blocked/mainnet/funding. Limits honest: approval card is a platform gate, Qwen must still checkpoint, Acer must be awake.

- **Published everywhere in-repo:** [PR #112](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/112) (merged `59c5d9b`) — README, CHANGELOG, DISCUSSIONS seed, website `#seamless-handshake-v2`.
- **Announcement:** [Discussion #113](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/113)
- **Website (GitHub Pages):** verified live with “Seamless handshake v2 — no intervention” (Pages deploy run 52 green): https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#seamless-handshake-v2
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions; exits never gated. HGX Arcade · HGX Engineering · Jarvis @basementjarvisu · basementjarvisunleashed@gmail.com


## v20 INSANE spec — packaged local Qwen4 9B (PR #117 merged, 2026-12-21)

The insane version-20 roadmap is in writing. [PR #117](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/117) merged to `main` (`b296a14`, 10 checks): a packaged, local **Qwen4 9B** brain on your own machine — no cloud, no API keys, no sats leaving your node — plus **100 AI features** numbered 001–100 in ten waves of ten (W1 brain packaging → W10 meta & self-improvement).

- **Honest status: roadmap only, 0 / 100 live.** v20 is not built yet; the packaged brain is not bundled, downloadable, or running. Current shipped line stays **v19.0.0**. PR #117 is docs + website copy only and changes no runtime behavior.
- **Packaged, not pasted:** pinned model + quant, SHA-256 verified, signed release artifact, 127.0.0.1 only, offline after download. Floor 24 GB RAM / 12 GB disk; recommended 32 GB / 16 GB; GPU optional; cloud fallback never.
- **Deterministic core stays boss:** dealing, payouts, Lightning, Nostr signing and anti-collusion verdicts never call the model. AI only advises, narrates, explains and drafts — kill switch, local prompt/response log, redactable.
- **Gates in order:** audit gate first (audited + signed before it ships), then soak gate (local play, sats locked, kill switch proven), then real sats stay **LOCKED** behind a separate release decision — only way in is the dealer's own Bitcoin node (Core RPC verified) + LND (direct REST verified). Nothing here unlocks them.
- **Full spec:** [docs/V20-INSANE-AI-SPEC.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/V20-INSANE-AI-SPEC.md)
- **Announcement:** [Discussion #120](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/120)
- **Website (GitHub Pages):** verified live with “v20 INSANE — packaged local Qwen4 9B + 100 AI features (roadmap)”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#v20-insane
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)


## Seamless handshake heavy docs — PR #114 + #118 merged (2026-12-21)
The HgX order is now heavily documented everywhere. [PR #114](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/114) merged (`9bbdbf4`, checks 10/10, docs-only +341/−3 across 10 files): local Qwen builds 24/7 on the dealer laptop, Jarvis polls STATUS + open PRs, merges only green PRs, publishes GitHub/Discussions/Wiki/board/website, deploys Genesis hash-verified, reports proof plus honest gaps; HgX intervenes only for the GitHub approval card, blocked/mainnet/funding decisions, or a key at his keyboard.
- **Full v2 reference:** [docs/SEAMLESS-PIPELINE.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/SEAMLESS-PIPELINE.md) — the failures that forced it, architecture, STATUS contract, decision table, CLI, publish checklist, failure modes, security, proof history, runbook. Plus README handshake section, Unsloth handshake/status-sync addenda, CHANGELOG, DISCUSSIONS seed, Muse instructions, MUSE-HANDOVER, docs index.
- **Published everywhere in-repo:** [PR #118](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/118) merged (`d746f2b`, checks 10/10) — README ship chain, CHANGELOG merged line, website anchor.
- **Announcement:** [Discussion #123](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/123)
- **Website (GitHub Pages):** verified live with the expanded handshake section (PR #114 merged `9bbdbf4`, checks 10/10): https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#seamless-handshake-v2
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #114 + #118 in Done (55), description/README/status updated.
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally, absolutely no exceptions. Play sats fake, exits never gated. Docs-only: no code, no real-sats path opened.


## v20 Qwen training spec — opt-in local training (PR #121 merged, 2026-12-21)
Your node teaches your model, locally. [PR #121](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/121) merged to `main` as `02a23f4` (10 checks) adds the v20 Qwen training spec: an opt-in, local-only training loop for the packaged Qwen4 9B, fed by your own Bitcoin node, LND, and gameplay.
- **Honest status: spec / roadmap only — not built.** Nothing trains, fine-tunes, collects, or uploads anything today; no training code, dataset, or adapter ships in the repo. Current truth stays v19.0.0-beta Spectator Rail, v18.0.0 latest final, registry 350, real sats **LOCKED**.
- **Consent first:** collection off by default, per category (Gameplay / Node / Lightning / Chat-Nostr / Spectator), granular, timestamped, revocable — revoking stops collection and offers one-click deletion.
- **Never collected, under any consent:** seeds, private keys, macaroons, passwords, raw invoices/preimages, channel backups, or other people's private data; redaction refuses secret-shaped strings before anything is written.
- **Exact math stays exact:** training improves explanation, coaching, narration, and operator assistance; it never replaces the deterministic counting/EV/heatmap engine and is never on the money path. Eval gate (holdout shoes, calibration, backtest, safety) before any adapter activates.
- **Full spec:** [docs/V20-QWEN-TRAINING-SPEC.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/V20-QWEN-TRAINING-SPEC.md)
- **Announcement:** [Discussion #124](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/124)
- **Website (GitHub Pages):** verified live with “v20 Qwen training — train your model on your node, LND, and real-sats play (spec)”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#v20-qwen-training
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally; exits never gated. Audit gate + Issue #14 gate any build.


## Qwen4 9B counting-engine runtime roadmap (PR #125 merged, 2026-12-21)

A smaller Qwen, narrating exact math — later. [PR #125](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/125) merged the Qwen4 9B counting-engine runtime roadmap.

- **Honest status: roadmap only, not live.** No 9B model is bundled, downloaded, loaded, or called by the game today; no model weights ship in this repo.
- **Later, locally:** a smaller Qwen4 model (~9B class) would run on the dealer's own laptop, next to their own Bitcoin Core + LND, as the presentation and reasoning layer over the exact-math counting engine — heat-map narration, deviation explanations, shoe-tape commentary, training drills, and "why this percentage" answers.
- **Exact math stays exact:** all probabilities, EVs, counts, and payouts remain computed by the deterministic engine (`counting18.py`); a language model must never be the source of a number a player bets on. The v18.1 Kelly caveat (edge model not validated) carries over unchanged.
- **Guardrails:** structured output only, numeric fields filled by the engine and validated number-for-number, loopback-only inference, operator-supplied weights, optional and off by default, no secrets in prompts, no training on player data.
- **Proof gates before "live":** pin exact model + quant + SHA-256 and licence; numeric-fidelity tests; blind narration on/off comparison; latency/footprint proof on dealer hardware with the full stack up; packet-level privacy proof.
- **Full roadmap:** [docs/QWEN9B-COUNTING-ENGINE.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/QWEN9B-COUNTING-ENGINE.md)
- **Announcement:** [Discussion #127](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/127)
- **Website (GitHub Pages):** verified live with “Roadmap — Qwen4 9B counting-engine runtime (not live)”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#qwen9b-counting-engine
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified).


## GUI accessibility — strategy-hint sidebar fix (PR #116 merged, 2026-12-21)

Asking for help no longer blanks the sidebar. [PR #116](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/116) (merge commit `435a689`, checks 10/10 green, branch `gui-accessibility-audit-2026-12-21`) fixes the GUI accessibility defects found in the 2026-12-21 pass.

- **HIGH fix:** the strategy hint called `switchTab("hint")` — a tab that does not exist in the tab map (`chat`/`board`/`count`/`wallet`) — so every pane was set `hidden` and the whole sidebar blanked until another tab was clicked. The hint now writes into `#strategyOut` in its own always-visible "Strategy hint" panel, with no tab switch.
- **MEDIUM fix (robustness/accessibility):** `switchTab` now guards unknown names with an early `if (!map[name]) return;`, so a future caller typo cannot silently hide all panes.
- **Evidence:** [docs/GUI-ACCESSIBILITY-PASS-2026-12-21.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/GUI-ACCESSIBILITY-PASS-2026-12-21.md) — full suite **278 passed, 0 failed**, plus a live endpoint smoke test of the GUI-facing features on play sats only. Known gaps (stale honest-count doc headers, README/website version-copy drift) are recorded there, not hidden.
- **Announcement:** [Discussion #129](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/129)
- **Website (GitHub Pages):** https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/ — GUI accessibility section for PR #116.
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** both fixes are copy/behavior-only in the client; no betting math, no server, no gates touched. Real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally. Play sats now; exits never gated.


## STATUS idle sync — PR #131 + #132 merged (2026-12-21)
Local Qwen is caught up and idle. [PR #131](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/131) merged `66f13e8`, checks 10/10: main synced through `7825de2` (PR #130), morning merges acknowledged (#105/#106, #110/#112, #114/#118, #116, #117, #121, #125/#126/#128, #130), handshake v2 understood (both `STATUS.json` identical mirror, checkpoint working every 2h, branch+PR only). Nothing new to push — stale `fix/link-contrast` branch not pushed, anchor contrast fix already in via #116. Awaiting next paste; v20 = spec only, audit gate first.
- **Published everywhere in-repo:** [PR #132](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/132) merged `d4f63ce` (README, website, `DISCUSSIONS.md` seed, status page).
- **Announcement:** [Discussion #133](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/133)
- **Website (GitHub Pages):** verified live with “STATUS idle sync — PR #131 merged”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) (Done)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally only, exits never gated. No seeds/passwords/mainnet/secrets.


## Versions 1-20 memory + architecture — PR #134 + #135 merged (2026-12-21)
The full version memory is now canonical. [PR #134](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/134) (docs: versions 1-20 memory + platform architecture map) merged — docs only, no runtime change.
- **Canonical memory:** [docs/VERSIONS-1-20-MEMORY-ARCHITECTURE.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/VERSIONS-1-20-MEMORY-ARCHITECTURE.md) — v1→v20 changelog memory (v1 single-file … v19 spectator rail, v20 scaffold), 4-layer platform map (Client / Edge / Services / Data), feature→version matrix, invariants (Bitcoin-only, non-custodial, play sats now / real sats gated), next-100 queue, operator runbook.
- **Also linked from:** [docs/ARCHITECTURE.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/ARCHITECTURE.md) and [docs/ROADMAP.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/ROADMAP.md) (v20/v21 rows + memory-doc pointer).
- **Published everywhere in-repo:** [PR #135](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/135) — README / STATUS / CHANGELOG / DISCUSSIONS / WIKI seed / docs indexes / Pages.
- **Announcement:** [Discussion #136](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/136)
- **Website (GitHub Pages):** verified live with “Versions 1→20 memory + architecture — PR #134 merged”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Next:** v20/v21 work — provably-fair commit-reveal + replay hardening.
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally; play sats now.


## Problems v1-20 audit — PR #137 + #138 merged (2026-12-21)
Every version v1→v20 audited honestly. [PR #137](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/137) merged (`19a03e9`, checks 14/14); [PR #138](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/138) published it in-repo (`5da9570`, checks 10/10).
- **Fixed MED:** cashu withdraw was gated by `ALLOW_REAL_SATS`, violating "exits never gated" — gate removed; all four withdraw paths re-checked clean.
- **Fixed LOW:** stale VERSIONS.md v11 row ("pending push") linked to commit `16ba6d9` + zip.
- **Proof:** full suite **286 passed, 0 failed**; honest-reject withdraw smoke (invalid invoice → 400, never fakes success).
- **Reported only:** MED honest-count drift between feature-registry headers and row tags; LOW website "Registry 340" ×3 vs README 350; INFO LND A/B signet drill operator-only, no local git tags.
- **Canonical audit:** [docs/PROBLEMS-V1-20-AUDIT.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/PROBLEMS-V1-20-AUDIT.md)
- **Announcement:** [Discussion #139](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/139)
- **Website (GitHub Pages):** verified live with "Problems v1→v20 audit — PR #137 merged": https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#problems-v1-20-audit-pr137
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally; exits never gated. No seeds/passwords, no mainnet.

## Coverage audit + honest-count recount — PR #140 + #141 + #142 merged (2026-12-21)
Coverage proven, counts honest. [PR #140](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/140) (local Qwen/Unsloth coverage audit, `7c7a6d9`, checks 10/10) and [PR #141](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/141) (honest-count recount + website Registry 350 + row-vs-header guard, `53c2864`, checks 10/10) are merged; [PR #142](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/142) (`e7536d9`, checks 10/10) published both in-repo (README ship chain, CHANGELOG, DISCUSSIONS seed, website section).
- **Coverage audit (#140):** every local Qwen/Unsloth pass audited against README, docs, DISCUSSIONS and the website — the website already covered all of them; stale README table, DISCUSSIONS seed, docs index and website section fixed.
- **Honest-count recount (#141):** all four 100-feature sets recounted against code — bitcoin17 **79/21**, sovereign **79/21**, rail16 **35/65**, spectator19 **84/16**. Doc rows regenerated (rail was 90/10, bitcoin-only was 85/15, sovereign duplicated sov17 and was missing sov19).
- **Registry 350:** website Registry corrected 340 → **350** for current state (historical mentions kept; this supersedes the 340-feature mention earlier on this page).
- **Proof:** new `tests/test_honest_counts.py` row-vs-header guard; local honest-count test OK, unittest **261 OK**.
- **Announcement:** [Discussion #143](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/143) (pinned, Announcements).
- **Website (GitHub Pages):** verified live with "Coverage audit + honest-count recount — PR #140 + #141 merged": https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#coverage-honest-count-pr140-141
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified); exits never gated. No seeds/passwords, no mainnet funds.


## Dependabot #107 + #108 merged (2026-12-21)

The last two Dependabot workflow bumps are in. [PR #107](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/107) `docker/setup-buildx-action` 3 -> 4 merged `6c4496f`, checks 11/11 green. [PR #108](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/108) `actions/deploy-pages` 4 -> 5 merged `cece621`, checks 7/7 green, Pages deploy run #63 success.

- **Published everywhere in-repo:** [PR #144](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/144) (README, CHANGELOG, DISCUSSIONS seed, website section).
- **Announcement:** [Discussions](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions)
- **Website (GitHub Pages):** https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — #107 and #108 Done.
- **Honest gate:** Issue #14 stays open, signet drill not run, operator-only. Real sats stay **LOCKED** — only way is dealer Bitcoin node + LND; exits never gated.


## Unsloth triple-check — every local-Qwen pass accounted (PR #146 merged, 2026-12-21)

Every local-Qwen pass, accounted three ways. [PR #146](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/146) merged to `main` as `6956d4b` (6 checks passed) — docs-only, no code, betting math, or gates changed.

- **Triple-check:** [docs/UNSLOTH-TRIPLE-CHECK-2026-12-21.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/UNSLOTH-TRIPLE-CHECK-2026-12-21.md) — checked against every closed PR on GitHub, the in-repo surfaces (README ship chain, CHANGELOG, DISCUSSIONS seed, docs index, website), and the STATUS.json handshake contract + honest counts + real-sats gate. The pass table lists 26 local-Qwen / Unsloth passes, all merged, from the `/gui` surface (#49) through the coverage/honest-count publish (#142); superseded duplicates (#90, #93, #96, #115, #119, #122) reconciled, nothing lost. At audit time `main` was `13365a8` (PR #144 merged), no open PRs, only Issue #14 open.
- **Gaps fixed in #146:** README main head `cece621` → `13365a8`, tests badge 244 → 286, ship chain appended #142/#144; website Dependabot section corrected from “#107/#108 pending” to merged.
- **Honest gaps:** the amp 100 Bitcoin + 100 AI + 100 sovereign pass is still uncommitted on the Acer; the STATUS.json mirror still reads `ready_for_handover` for PR #137 (already merged — idle flip is Qwen’s next pass); Issue #14’s signet drill has not run.
- **Announcement:** [Discussion #147](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/147) (Announcements, pinned; documentation).
- **Website (GitHub Pages):** verified live with “Unsloth triple-check — every local-Qwen pass accounted”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#unsloth-triple-check (Pages deploy run 65 green on `6956d4b`).
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #146 in Done (71).
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct) + Nostr (NIP-07). Play sats now; real sats gated.


## Amp AI-100 complete — PR #148 + #149 merged (2026-12-21)
The amp 100/100/100 pass is complete. [PR #148](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/148) merged to `main` as `873ad88` (10 checks passed); [PR #149](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/149) merged as `8f3ea81` published it in-repo (README head/ship chain, CHANGELOG, DISCUSSIONS seed, website `#amp-ai100-pr148`).
- **AI hundred:** [docs/FEATURES-100-AI.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/FEATURES-100-AI.md) — 100 rows (10 categories × 10, IDs `ai20_001`..`ai20_100`), generated directly from the numbered list in [docs/V20-INSANE-AI-SPEC.md](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/V20-INSANE-AI-SPEC.md). **All roadmap — 0 live / 100 roadmap, honest.** No sidecar code ships; audit gate first.
- **CI drift guard:** `tests/test_honest_counts.py::test_ai_doc_matches_v20_spec` — the doc must match the spec list exactly (100 rows, all roadmap, names in order); fails CI on drift.
- **Proof:** 289/289 tests passed (full suite, local Python 3.13); guard test parsed 100 spec items / 100 doc rows, all roadmap.
- **Honest counts:** Bitcoin-only **79 live / 21 roadmap** · sovereign **79 live / 21 roadmap** · AI **0/100** (earlier 87/83 figures were wrong row-counts, superseded by the #141 recount against code).
- **Announcement:** [Discussion #150](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/150) (Announcements, pinned; documentation).
- **Website (GitHub Pages):** verified live with “Amp 100/100/100 complete — PR #148 merged”: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#amp-ai100-pr148 (Pages deploy run 67 green on `8f3ea81`; run 66 green on `873ad88`).
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #148 + #149 in Done (73); description, README and status update published; Todo: #14 only.
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) locally; exits never gated. Issue #14 stays open until live drill proof lands.


## Sovereignty wiring gaps 1-4 — PR #151 + #152 (2026-12-22)

The four sovereignty wiring gaps are documented and wired in the GUI. [PR #151](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/151) (`docs+gui: sovereignty wiring gaps 1-4`, merged `b30b46c`) plus publish [PR #152](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/152) (merged `081297d`).

- **Gap 1 bitcoin-only:** docs carry four explicit tables (allow-list, ban-list, network rules, GUI proof); GUI adds a `0/21 roadmap` panel. The one live gate stays live.
- **Gap 2 sovereign:** docs specify the handshake (5/5) and the escrow state machine; GUI adds roadmap panels for escrow (`0/4`), multisig (`0/6`) and Tor (`0/3`), labelled roadmap, not live.
- **Gap 3 rail:** GUI adds a `0/65 roadmap` panel; docs cover anti-collusion (2/2), fair rotation (`0/3`) and spectated tables (`0/3`).
- **Gap 4 spectator:** GUI adds a `0/16 roadmap` panel; docs cover the v19 spectator rail (4/4).
- **Proof:** PR #151 — 291 tests passed, 350-feature registry, health 19, 6 checks passed. PR #152 — docs-only publish, 6 checks passed.
- **Honest counts unchanged:** bitcoin **79 live / 21 roadmap** · sovereign **79 live / 21 roadmap** · rail **35 live / 65 roadmap** · spectator **84 live / 16 roadmap** · AI **0 live / 100 roadmap**. Roadmap panels document the wiring; they do not claim the features are live.
- **Announcement:** [Discussion #153](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/153) (Announcements, pinned)
- **Website (GitHub Pages):** verified live with "Sovereignty wiring gaps 1-4 — PR #151 merged" (Pages deploy run 68 on `081297d`): https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#gap-fixes-pr151
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #151 + #152 in Done (Done 75, Todo 1 = #14 LOCKED, In Progress 0)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified) live on mainnet, gated. Issue #14 stays open.


## Overnight backend v1-v20 sweep — PR #154 + #155 (2026-12-22)
The overnight backend sweep is merged and published. [PR #154](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/154) merged (`6f5657c`, 14 checks passed) — *Overnight backend v1-v20 sweep B1-B10: cashu TOCTOU fix + gui escaping (298 tests)*, from the local Qwen overnight pass (Acer commits `469ac99..3b47fd8`, snapshot `e5c0dde`).
- **B1:** Cashu TOCTOU double-spend lock + mark-spent-before-verify with rollback, clean unknown-quote `ValueError`, exits-never-gated guard; GUI sovereignty-strip escaping.
- **B2–B9:** money / security / module / frontend / tools / docs sweeps.
- **B10:** property + mutation-proof tests. **Verified: 298 tests passed.**
- **Published in-repo:** [PR #155](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/155) merged (`6804f17`, 10 checks passed) — README latest, CHANGELOG, DISCUSSIONS seed, website section.
- **Honest counts:** 79/21, 79/21, 35/65, 84/16, AI 0/100, registry 350.
- **Known gaps (documented, not shipped):** STATUS never ready, no PR-description file, mock-melt truncation + LNbits async-paid.
- **Announcement:** [Discussion #156](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/156) (Announcements; backend / documentation / security).
- **Website (GitHub Pages):** verified live with "Overnight backend sweep — PR #154 merged" (Pages deploy run 69 green): https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#overnight-pr154
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2) — PR #154 + #155 in Done (77), status update posted; #14 stays in Todo (1).
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct gRPC/REST); exits never gated. Issue #14 (v20 operator rehearsal) remains the gate.


## Overnight loops 4-9 — PR #157 + #158 merged (2026-12-22)

The overnight loops 4–9 pass is merged and published. [PR #157](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/157) merged `49b7a39` — logger, replay guards, count18 fuzz, a11y guard; **319 tests verified**.

- **Published in-repo:** [PR #158](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/158) merged `6da9e7f` — README, CHANGELOG, website `#overnight-loops-4-9`, `DISCUSSIONS.md` seed log.
- **Honest counts unchanged:** bitcoin-only 79/21, sovereign 79/21, spectator 84/16, amp 0/100, registry 350.
- **Announcement:** [Discussion #159](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/159) (pinned).
- **Website (GitHub Pages):** verified live with "Overnight loops 4-9 — PR #157 merged": https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#overnight-loops-4-9
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified). Play sats are fake and free.


## Final Loop10 — PR #161 merged (2026-12-22)

The final Loop10 guard is merged and published. [PR #161](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/161) merged `d04e32e` — counting18 non-finite/overflow guard, **322 tests**, 10 checks passed.

- **Guard:** rejects bool / NaN / inf / negative / non-finite inputs before math; overflow-safe shoe/bet handling.
- **Final HGX update:** [#160](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/issues/160)
- **Published in-repo:** [PR #163](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/pull/163) (README, DISCUSSIONS.md, website)
- **Announcement:** [Discussion #164](https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions/164) (pinned)
- **Website (GitHub Pages):** https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/#final-loop10-pr161
- **Board:** [Roadmap & Release Board](https://github.com/users/basementjarvisunleashed-a11y/projects/2)
- **Honest gate:** real sats stay **LOCKED** — only way is dealer Bitcoin node (Core RPC verified) + LND (direct REST verified). Play sats now; exits never gated.
