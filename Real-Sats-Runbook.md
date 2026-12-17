# Real Sats Runbook — Gates Before Money

**Default state: LOCKED.** Free play uses fake sats. Real-sats play is gated by design and only an operator who has completed every gate below — legal, technical, financial and responsible-play — may even consider opening it, in a jurisdiction where it is lawful. This Wiki page does not open that gate, and nothing here is legal, tax or financial advice.

Canonical runbook: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/REAL-SATS-RUNBOOK.md

## Player view (what you should expect)

- Fake-sats demo at https://basementjarvisunleashed-a11y.github.io/21-sats-lightning-blackjack/ — 21,000 free play sats, no deposit.
- Any site/DM asking you to send sats to "unlock", "verify" or "double" is a scam until proven otherwise by a signed operator announcement you verified yourself.
- Never paste seed/nsec/macaroons anywhere. NIP-07 signing only.
- Limits, cool-off, self-exclusion and exit must work before, during and after any session ([[Responsible Play]]).

## Operator gates (all must be green, no blanks)

### Legal / compliance
- [ ] Written legal review for every jurisdiction served; geo-blocking where required
- [ ] Age verification, terms, privacy, dispute/refund policy published
- [ ] Tax/accounting, AML/KYC obligations assessed with professionals
- [ ] Gambling licence where required — or do not operate real-sats play

### Technical
- [ ] [[Self Host Node LND Nostr]] checklist complete; testnet/signet rehearsal passed
- [ ] Provably-fair proof (`/api/proof`) verified by an independent checker
- [ ] Invoice/payment idempotency, expiry, refund and double-spend handling tested
- [ ] Least-privilege macaroons, SCB backups, watchtower, monitoring/alerts, incident runbook
- [ ] Load, abuse, bot and collusion testing; rate limits; audit of money-adjacent code

### Financial
- [ ] Bankroll segregated from operating funds; max payout/loss caps enforced in code
- [ ] Liquidity/channel plan, fee budget, cold-storage sweep policy
- [ ] Reconciliation: ledger vs LND vs on-chain, daily, with discrepancy halt
- [ ] Kill switch tested: stop deposits/bets instantly, honour withdrawals/exits

### Responsible play
- [ ] Deposit/loss/time limits, reality checks, cool-off, self-exclusion live and tested
- [ ] Help resources localised and visible; staff escalation path
- [ ] No bonuses/pressure mechanics targeting losing or excluded players

## Incident rules

Halt first, communicate second, investigate third. Preserve logs/proofs, never quietly edit history (hash-chained records exist precisely so history cannot be quietly edited), and publish a post-mortem in Discussions.

## Links

- README: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/README.md
- Docs: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/README.md
- Discussions: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/discussions
- Security: https://github.com/basementjarvisunleashed-a11y/21-sats-lightning-blackjack/blob/main/docs/SECURITY.md

---
*[[Home]] · [[Self Host Node LND Nostr]] · Next: [[Releases]] · Safety: [[Responsible Play]]*
