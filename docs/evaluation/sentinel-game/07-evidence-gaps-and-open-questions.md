# 7. Evidence Gaps and Open Questions

## 7.1 Method and Data Quality

| Source | Covers | Quality |
| --- | --- | --- |
| [Sentinels](https://dune.com/safe/safenet-sentinels), [Arbitration](https://dune.com/safe/safenet-arbitration) and [Network revenue](https://dune.com/safe/safenet-network-revenue) dashboards | Participation, earnings, bonds, dispute rate and timing, fees | Good. Dispute totals match the on-chain extraction exactly. Small mismatches inside the revenue dashboard: the 30-day request count is 1,128 while its daily chart sums to 1,109, and fees are 451.2 against 443.6 in the daily chart. |
| On-chain extraction of all `SentinelOracle` logs and receipts (Gnosis blocks 48,752,182–49,835,583) | Bond lock durations, concurrent locked capital, rulings and their texts, gas | Exact for successful transactions. Reverted transactions could not be enumerated through public RPC. The scripts were run outside the repository and can be added to it if reviewers want them to be reproducible. |
| Contract source (`78dbf29`) and `.env.aegis.sample` | Mechanics and parameters | Exact. The on-chain behavior matches it. |
| [Safe docs: economics](https://docs.safefoundation.org/safenet-aegis/economics/overview) and the [Charter](https://github.com/safe-research/safenet-charter/blob/main/Safenet_Arbitration_Charter.md) | Grants, slashing policy, arbitration process | Official, but the grant rules are only loosely specified (§7.2). |
| Grant scoring script ([`safenet-staking-scripts`, `src/data/sentinels.ts`](https://github.com/safe-fndn/safenet-staking-scripts/blob/main/src/data/sentinels.ts)) | How Sentinel participation is scored for grants | Exact for the score. The threshold and the grant amount are applied elsewhere and were not reviewed. |
| Operator feedback | Pain points, reasons for leaving | Second-hand only, relayed by the project lead: "high bond requirements in combination with long arbitration times", and OpenCover left because SAFE rewards did not cover its expenses. No interviews were held for this baseline. |

Assumptions used:

- SAFE = 0.06 USDC.
- xDAI ≈ 1 USD.
- An opportunity cost of 5% a year on stablecoin capital (§4.5), used for illustration only.
- Gnosis block time ≈ 5 s.

## 7.2 Gaps Deferred From This Baseline

| # | Gap | Why it matters | How to close it |
| --- | --- | --- | --- |
| G1 | **Operator interviews.** We do not know why no-commits happen (capital, downtime, engine errors, or deliberate abstention). | W2, W6 and W7 rest partly on inference. | A structured interview with the 4 operators (questions in §7.3) plus their sentinel logs. |
| G2 | **Council effort per case.** We know the elapsed time, not the person-hours, the tools, how many members review each case, or recusals. | Needed to price arbitration and to judge which automation pays off (W1). | Council time log over 2–4 weeks, plus a walkthrough of 5 recent cases. |
| G3 | ~~Identity of `0x3bf9…40a5`~~ **Resolved:** a test-phase Sentinel that never moved to production but is still enrolled. Why `0x0637…c3ca` was removed is still open. | W7. | Governance records. |
| G4 | **Reverted transactions and gas.** Reverted commits (IntentGuard: 1,162 according to Dune) and reverted `finalize` races are not fully enumerated. | W8. Gas is negligible either way. | Dune query on `gnosis.transactions` filtered by Sentinel address and success. |
| G5 | ~~Why OpenCover stopped~~ **Resolved:** SAFE-based rewards did not cover its expenses (operator feedback via the project lead). | Confirms W6: below the grant threshold, fees alone do not sustain a Sentinel. | Done. |
| G6 | **How grant participation is defined.** Mostly **resolved:** the score is valid reveals divided by all requests in the period ([`safenet-staking-scripts`](https://github.com/safe-fndn/safenet-staking-scripts/blob/main/src/data/sentinels.ts); see [§1](./01-current-game.md#safe-grants)). Still open: the exact threshold comparison ("about 75%"), how "up to" 400k is reached, and how "full reference check coverage" is verified. None of these is in the scoring script or on the [staking rewards page](https://docs.safefoundation.org/safenet-aegis/staking/rewards). | The size of the cliff in §5.2. | Document the Sentinel grant rules on the staking rewards page, next to the code that applies the threshold. |
| G7 | **Whether the ~3 possibly insecure single-vote approvals are real.** | W3 severity. | Re-assess the 291 single-vote approvals with a second engine, or by sampling them for the Council. |
| G8 | **Precise classification of the 91 rulings** by pattern (for example, an approval to a known router, or a transfer to a new recipient) and by whether a deterministic check or committed evidence could have settled them. | Sizes the potential of automatic or evidence-backed rulings (W1, E5). | Analyse the ruling texts, which are on chain and already extracted. |

## 7.3 Questions for Operators

1. What decides whether you commit to a request: balance checks, engine confidence, or something else?
2. How much capital would you hold for bonds at today's volume, and how much at 10 times the volume? Where does that capital come from (treasury, borrowed, per-period top-up)?
3. How do you account for bond capital locked in disputes? Have you ever skipped requests because of it?
4. Would you supply machine-readable evidence (a simulation trace or a rule-specific proof) with an `insecure` vote, if that shortened arbitration?
5. How do you decide to dissent from what you expect your peers to vote? Have you ever not dissented because of the cost?
6. Which would you prefer: a pooled stake with internal accounting, or a bond per request?

## 7.4 Open Questions for the Implementation Project

- **Arbitration latency target.** What ruling time is acceptable to users and operators, and is the Council willing to commit to it (an SLA, on-call cover, or a backup arbitrator)?
- **Evidence protocol.** Should committing evidence be mandatory for `insecure` votes, and what format makes it machine-checkable? The 1024-byte reveal context from `8f048de` is a starting point, but it is optional.
- **Quorum.** What is the minimum number of independent votes needed before validators attest? What happens below it: a timeout and "no reliable result", or something else?
- **Bond held during arbitration.** Can `bond − slash` be released at freeze without weakening anything the dry-run terms rely on? Section 4.3 shows this removes most of the capital problem today.
- **Outcome after a ruling.** Should a `secure` ruling lead to attestation? This is a Charter change (Article I) as well as a protocol change.
- **Sequencing with the planned slashing revision (Q1 2027).** Raising the slash before ruling latency and the bond lock are fixed would make W2 and W5 worse.
- **Permissionless entry.** Is it in scope, given that operators say willing Sentinels exist and capital is the barrier?
