# Self-Host: Node + LND + Nostr

Run your own arcade. Your keys, your node, your rules — and your responsibility. This page is the map; the runbooks in `docs/` are the territory. **Start on testnet/signet or free play. Never learn node operations with money you cannot lose.**

## Stack at a glance

| Layer | Role | Doc |
|---|---|---|
| 21 Sats app | Lobby, table, engine, proof APIs. Docker or Python stdlib, zero deps, ~60s | `docs/SELF-HOST.md`, `docs/DEPLOY.md` |
| Bitcoin Core | Verify blocks/tx yourself; ZMQ/RPC for LND | `docs/SELF-HOST.md` |
| LND | Lightning invoices/payments, channels, macaroons | `docs/SELF-HOST.md`, [[Real Sats Runbook]] |
| Nostr | NIP-07 identity/signing, portable reputation, relays | `docs/NOSTR.md` |
| Reverse proxy/TLS | HTTPS, rate limits, headers | `docs/DEPLOY.md`, `docs/SECURITY.md` |

Doc base: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/

## 60-second free-play instance

```bash
git clone https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack.git
cd 21-sats-lightning-blackjack
# Follow README quickstart / docs/SELF-HOST.md (Docker recommended)
```

Verify: lobby deals free play, `/api/features` shows the 330 registry, `/api/proof` verifies a finished hand, PWA/offline works, limits/cool-off/self-exclusion are reachable in ≤2 clicks.

## Adding Bitcoin Core + LND (operator path)

1. Sync Bitcoin Core fully; enable txindex/ZMQ as LND requires; prune only if you understand the trade-offs.
2. Create LND wallet offline-safe: seed on paper/metal, never photographed, never in git, never in a Wiki/issue/Discussion.
3. Least-privilege macaroons for the app (invoice-only where possible); admin macaroon stays off the app host.
4. Channels: start tiny, reputable peers, watchtower, static channel backups (SCB) after every channel change, tested restore.
5. Monitoring: disk, sync height, channel balances, invoice expiry, failed payments, TLS expiry.
6. Backups: encrypted, off-host, restore-drilled. An untested backup is a rumour.

## Nostr identity

- Players: guest by default; optional NIP-07 signer (keys stay in signer). Never paste nsec into a website.
- Operators: publish operator npub, relay list and signed announcements; verify announcements by signature, not screenshot.
- Details: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/NOSTR.md

## Security checklist (no blanks)

- [ ] HTTPS everywhere, HSTS, secure cookies, rate limiting
- [ ] Secrets in env/secret store, `.env` git-ignored, rotated on suspicion
- [ ] Firewall: only 443 (+ Lightning 9735 if public node) exposed; RPC never public
- [ ] Updates: pinned versions, changelog read, rollback plan, testnet first
- [ ] Logs without secrets; alerting on auth failures and payment anomalies
- [ ] Responsible-play controls on before any real-sats gate opens

## Links

- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs index: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Hosted demo: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions

---
*[[Home]] · [[Rail Side]] · Next: [[Real Sats Runbook]]*
