![21 Sats Lightning Blackjack - HGX Arcade](https://raw.githubusercontent.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/main/assets/banner.svg)

# Why Self-Sovereign?

**Your keys. Your node. Your rules.** 21 Sats is built so you never have to trust a custodian to play, verify, or leave: guest free play, NIP-07/46/55 signing (keys stay in your signer), provably-fair committed decks you can verify, and a self-host path on your own Bitcoin node + Lightning (LND). See [[Sovereign 100]], [[Self Host Node LND Nostr]], and [[Real Sats Runbook]].

## Custody concentration - the Onramp evidence

Source for the figures in this section: **Cubellis, "The Repricing", Onramp, December 2026** (cited as provided to this project; check the original for methodology, definitions, and date ranges before quoting further).

- **Exchange hack scale:** Binance, October 2026 - **$6.36B**, cited as roughly **4x the Bybit incident**. One venue, one failure domain, billions at risk.
- **ETF custodian concentration:** **more than 80% of spot Bitcoin ETF holdings with a single custodian** - regulated wrappers can still concentrate operational/counterparty risk in one place.
- **Rising concern:** the cited concern measure rose **14 -> 38** - custody risk is moving from niche worry to mainstream repricing.
- **Self-custody is not magic either:** Coldcard, **1,789 BTC** - an honest single-point failure on the self-custody side. One device, one seed, one mistake can still lose everything.

### The honest lesson

Neither "trust the big custodian" nor "one hardware wallet and chill" is sovereignty. Sovereignty is **redundancy + verification**:

1. **No single point of failure** - multisig / geographically separated backups, tested restore, inheritance plan. A single seed/device is a single point, whoever holds it.
2. **Verify, don't trust** - your own node validates blocks and payments; committed decks + `/api/proof` validate the game; `/api/features` validates feature claims.
3. **Least privilege** - invoice-only macaroons, signer-based identity, never paste seed/nsec/macaroons into any website.
4. **Exit always open** - limits, cool-off, self-exclusion, withdrawal/exit paths never blocked ([[Responsible Play]]).
5. **Fake sats first** - learn the table, counting, and heatmap with free play; real sats stay gated until legal/technical/financial/responsible-play gates are all green.

## How 21 Sats maps to that

| Risk | Design answer |
|---|---|
| Custodial balance disappears | No account/balance needed for free play; self-host your own instance |
| One custodian holds everything | Bitcoin-only, Lightning + on-chain settlement, your node verifies |
| Rigged shoe | SHA-256 committed decks, hash-chained history, `/api/proof` |
| Identity lock-in | Guest play + Nostr NIP-07/46/55 portable identity |
| Single-device failure | Docs stress backups, SCB, watchtower, restore drills - and honest labelling of roadmap vs live |

## Links

- Play free: https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/
- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions
- Citation: Cubellis, "The Repricing", Onramp, December 2026

---
*[[Home]] - [[Sovereign 100]] - [[Bitcoin Only 100]] - [[Responsible Play]]*
