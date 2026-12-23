# 2. Voting Participation

Source: [Safenet Sentinels dashboard](https://dune.com/safe/safenet-sentinels), data as of 2026-12-17 11:45 UTC (Gnosis block 49,834,964). "Participation" is valid reveals divided by eligible requests. An eligible request is one posted while the Sentinel was active. The full definitions are linked from the dashboard.

## 2.1 Per Sentinel

| Sentinel | All time | 30 d | 7 d | 24 h | Valid reveals | No commit | Reverted commits | SAFE published |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BlockSec | 92.4% | 87.3% | 76.7% | 86.0% | 2,366 | 175 | small (37 reverted calls) | 46,153.85 |
| Candide | 84.3% | 87.6% | 81.0% | 98.0% | 2,158 | 391 | 9 (30 d) | 46,153.85 |
| OpenCover | 46.3% | 50.0% | 0% | 0% | 1,185 | 1,360 | 1 (30 d) | 0 |
| IntentGuard | 10.6% | 5.0% | 0% | 0% | 272 | — | **1,162** (`transfer amount exceeds balance`) | 0 |
| `0x3bf9…40a5` (test-phase Sentinel, never moved to production) | 0% | 0% | 0% | 0% | 0 | 2,561 | 0 | 0 |
| `0x0637…c3ca` | removed, never eligible |  |  |  |  |  |  |  |

There were 2,561 eligible requests all time and 1,128 in the last 30 days.

The published SAFE amounts cover three periods, up to 24 Nov 2026, at 15,384.6 SAFE per period. The period ending 7 Dec has not been published yet.

## 2.2 Per Request

How many valid Sentinel responses each request received:

| Valid responses | 30 d | Share | All time | Share |
| --------------- | ---- | ----- | -------- | ----- |
| 0               | 69   | 6.1%  | 81       | 3.2%  |
| 1               | 115  | 10.2% | 332      | 13.0% |
| 2               | 391  | 34.7% | 982      | 38.3% |
| 3               | 516  | 45.7% | 979      | 38.2% |
| 4               | 37   | 3.3%  | 187      | 7.3%  |
| 5               | 0    | 0%    | 0        | 0%    |

- Only 3.3% of requests in the last 30 days got votes from all four active Sentinels. No request has ever received five votes, because `0x3bf9…40a5` has never voted. That address belongs to a Sentinel from the test phase that never moved to production, but it is still enrolled.
- **16% of requests in the last 30 days had at most one vote.**
  - A request with one vote is decided by that Sentinel alone.
  - A request with no votes is meant to time out and refund the fee. However, nobody calls `finalize` when no Sentinel committed. 71 such requests are still unfinalized, holding 28.4 USDC.e of sponsor fees in escrow (Dune: "held for undecided requests", 30 USDC.e).
  - Over the last 7 days, OpenCover and IntentGuard did not vote at all. In that window, effective redundancy was two Sentinels, BlockSec and Candide.

## 2.3 What the Data Says About the Assumptions

| Assumption | Holds? | Evidence |
| --- | --- | --- |
| Independent Sentinels give redundant coverage on every request | **No** | 16% of requests had 0–1 votes in the last 30 days. Only 2 Sentinels were active in the last 7 days. |
| The grant keeps Sentinels online | **Partly** | It works for the two Sentinels that qualify (both above 75%). The two that don't qualify have stopped. |
| Willing operators are the bottleneck | **No** | Operator feedback: capital, not willingness, is the constraint. IntentGuard's reverted commits show this directly. |
| Abstaining is visible and penalized | **Weakly** | It is visible on Dune. It is penalized only through the grant cliff. The protocol does not penalize it. |
| The permissioned set is curated | **Partly** | 1 of 5 enrolled addresses belongs to a test-phase Sentinel that never moved to production. It has never voted and is still active, because nothing removes inactive Sentinels automatically. |

## 2.4 Gaps

- The reasons behind no-commits (deliberate abstention, downtime, capital shortage or an engine error) cannot be told apart on chain. Operator logs or interviews are needed (see [evidence gaps](./07-evidence-gaps-and-open-questions.md)).
- The grant score ([`safenet-staking-scripts`](https://github.com/safe-fndn/safenet-staking-scripts/blob/main/src/data/sentinels.ts)) also counts valid reveals, but its denominator is every request in the period, not only requests posted while the Sentinel was active ([§1](./01-current-game.md#safe-grants)). Dune's figures therefore match the grant score closely but not exactly. The [staking rewards page](https://docs.safefoundation.org/safenet-aegis/staking/rewards) does not yet describe how Sentinel participation is scored.
- OpenCover stopped because the SAFE grant did not cover its expenses (operator feedback, relayed by the project lead). It never qualified for a grant, so its only income was its fee share.
