# Sentinel Game Evaluation: Production Baseline

This evaluation covers how the Safenet Aegis Sentinel game (fees, per-request bonds, commit/reveal votes, manual Security Council arbitration) has worked in production from 14 Oct 2026 to 17 Dec 2026. It establishes a measured baseline, tests the game's assumptions against data, ranks the weaknesses, and lists what the follow-on implementation project still needs to find out.

**As of:** Gnosis Chain block 49,835,583 (17 Dec 2026 12:37 UTC), against repository commit `78dbf29`.

## Contents

| File | Content |
| --- | --- |
| [1. The current game](./01-current-game.md) | Actors, parameters, lifecycle, payoffs, grants and arbitration as implemented |
| [2. Participation](./02-participation.md) | Per-Sentinel and per-request voting participation |
| [3. Disputes and arbitration](./03-disputes-and-arbitration.md) | Dispute frequency, handling time, rules disputed, who loses |
| [4. Capital and cost](./04-bonding-capital-and-cost.md) | Bond lock times, locked capital, capital model, operational cost |
| [5. Incentives](./05-incentives.md) | How fees, grants, bonds and arbitration shape behavior |
| [6. Ranked weaknesses](./06-weaknesses-ranked.md) | W1–W8 rated for security, participation and scalability |
| [7. Evidence gaps and open questions](./07-evidence-gaps-and-open-questions.md) | Data quality, deferred gaps, operator questions, open design questions |
| [8. Expert evaluation](./08-expert-evaluation.md) | Where in-depth expert input is needed, and in what order |

## Baseline at a Glance

| Metric | Value |
| --- | --- |
| Requests | 2,561 all time, about 40 a day (1,128 in the last 30 days) |
| Enrolled Sentinels | 5. Of these, 2 voted in the last 7 days, and 1 is a test-phase address that has never voted |
| Participation, all time | BlockSec 92%, Candide 84%, OpenCover 46%, IntentGuard 11% |
| Requests with ≤ 1 valid vote (last 30 d) | 16% (6% with none) |
| Approvals resting on a single vote | 291 (15% of approvals) |
| Dispute rate | 3.7% (about 9 a week) |
| Freeze to ruling | Median 28.6 h overall and **54.2 h over the last 30 days**; p90 94 h; max 280.8 h. No timeouts |
| Rulings | 59 secure, 32 insecure. 74% concern rule R-4.3 |
| Bond and slash per vote | 800 USDC.e and 0.40 USDC.e (0.05% at risk) |
| Bond lock time | 36 s undisputed; **26.7 h median** when disputed |
| Peak locked bonds per Sentinel | 12–17 bonds (9,600–13,600 USDC.e) |
| Capital needed to vote on every request | **about 20–22k USDC.e** per Sentinel today; about 66k at 10 times the volume |
| Fees collected | 1,025 USDC.e in total, about 2,000 USDC.e a year for the top Sentinel |
| SAFE grant (at 0.06 USDC) | about 923 USDC per two-week period, about 90% of Sentinel income |
| Gas | negligible (about 0.02 xDAI in total) |

## Findings in Brief

1. **Manual arbitration is the bottleneck, and it is getting slower** (W1).
   - Ruling time doubled over the last 30 days, and rulings follow office hours.
   - The Council collects all evidence itself and writes a structured rationale for each case.
   - 93% of disputes concern rules that require judgement, and many repeat patterns precedent already covers. Settling deterministic rules by program and requiring Sentinels to commit evidence are the quickest gains.
2. **Bond capital is set by how long arbitration takes, not by risk** (W2, W4).
   - An 800 USDC.e bond stays locked for days in a dispute to protect a 0.40 slash.
   - Voting reliably needs about 20k USDC.e per Sentinel today, and capital already limits participation: IntentGuard has 1,162 reverted commits.
   - Releasing everything above the slash amount at freeze would remove most of the problem under the current terms.
3. **Security rests on an unenforced assumption** (W3).
   - There is no quorum, and unanimous results are never reviewed. 15% of approvals came from a single Sentinel.
   - Sentinels voted `secure` on 33 transactions the Council later ruled insecure.
   - This has no on-chain effect yet, because no guard is bound. It becomes the top risk once the guard ships.
4. **Blocking is cheap and permanent** (W5).
   - Any split stops attestation, even when the Council rules the transaction secure, which it did in 59 of 91 cases.
5. **Participation follows the grant cliff** (W6, W7).
   - Not voting costs nothing under the protocol, but it costs the period's SAFE grant below 75% participation.
   - Sentinels therefore stay just above the threshold or drop to zero.
   - Once grants end in Oct 2027, fees cannot pay for operations plus capital.

## Assumptions That Hold

- Commit/reveal works mechanically. Bonds are always claimed, and the revenue dashboard's reconciliation checks all pass.
- The Council has ruled on every case before the 28-day timeout, and nothing has been declined as out of scope.
- Gnosis Chain gas costs make on-chain voting affordable.
- Operators willing to run a Sentinel exist. The barrier is capital, not interest.
