# 4. Capital and Operating Cost of Per-Proposal Bonding

Sources: a full extraction of `SentinelOracle` logs and receipts from Gnosis Chain (blocks 48,752,182–49,835,583), and the bond balances on the [sentinels dashboard](https://dune.com/safe/safenet-sentinels). A bond is counted as locked from the Sentinel's `commit` until its own `Claimed` event.

## 4.1 How Long Bonds Stay Locked

| Commitments | n | Median | p90 | p99 | Max |
| --- | --- | --- | --- | --- | --- |
| Undisputed | 5,751 | 36 s (7 blocks) | 40 s | 50 s | 78.9 h (one late claim; 30-day max 86 s) |
| Disputed | 231 | 26.7 h | 96.5 h | 255 h | 280.8 h |

- An undisputed bond is free again within a minute.
- A disputed bond stays locked about **2,700 times longer** (median to median). Disputes are 3.8% of requests, but they account for most of the capital tied up over time.
- The protocol allows a dispute to lock a bond for up to 28 days (`ARBITRATION_TIMEOUT`).

## 4.2 Capital Actually Tied Up

Simultaneously locked bonds per Sentinel, at 800 USDC.e each:

| Sentinel | Peak | Peak USDC.e | p95 / p99 | Time-weighted mean | Peak from disputes only | Peak from undisputed bursts |
| --- | --- | --- | --- | --- | --- | --- |
| BlockSec | 12 | 9,600 | 8 / 10 | 2.9 (2,291) | 10 (8,000) | 11 (8,800) |
| Candide | 17 | 13,600 | 8 / 10 | 2.6 (2,072) | 10 (8,000) | 17 (13,600) |
| OpenCover | 8 | 6,400 | 4 / 6 | 1.2 (925) | 6 (4,800) | 3 (2,400) |
| IntentGuard | 1 | 800 | 1 / 1 | 0.8 (627) | 1 | 1 |
| All Sentinels | 33 | 26,400 | 19 / 27 | 7.3 (5,828) |  |  |

- Two pressures drive the peaks:
  - **Bursts.** Proposals arrive in clusters, for example many Safe transactions proposed in the same block. Candide once had 17 bonds locked within one minute.
  - **Dispute backlog.** Up to 10 bonds were held in open arbitrations at the same time.
  - A Sentinel needs enough capital for both at once.
- As of 17 Dec, 8 bonds (6,400 USDC.e) are locked: 4 each for BlockSec and Candide, all in the 4 open disputes.
- **Capital already constrains participation.**
  - IntentGuard sent 1,435 `approve` transactions but only 272 commits went through. 1,162 commits reverted with `transfer amount exceeds balance`.
  - OpenCover holds no bond balance now, and its last commit was on 8 Dec. It stopped because SAFE grants did not cover its expenses, an economic decision rather than a capital shortage (§4.5).
  - Its account also holds no gas, so the immediate cause of its stop is not established ([evidence gaps](./07-evidence-gaps-and-open-questions.md)).
- **Comparison with holdings.** BlockSec holds about 10,400 USDC.e in total (7,183 free and 3,200 locked), close to its observed peak need of 9,600. Candide holds about 32,400 USDC.e.

## 4.3 Capital Needed to Vote on Every Request

Model:

- Locked bonds = burst buffer + dispute backlog.
- The dispute backlog is Poisson-distributed with mean `requests per day × dispute rate × mean ruling time`. This follows from Little's law.
- The required capital covers the 99th percentile of the backlog, plus a burst buffer of 17 bonds (the observed peak). The burst buffer is held constant across volumes, which is optimistic at higher volume.
- All amounts are per Sentinel, at an 800 USDC.e bond.

| Volume (requests/day) | Dispute rate | Mean ruling time | Mean dispute backlog | p99 backlog | **Required capital (USDC.e)** |
| --- | --- | --- | --- | --- | --- |
| 40 (today) | 3.8% | 75.7 h (last 30 d) | 4.8 | 11 | **22,400** |
| 40 | 3.8% | 45 h (all time) | 2.9 | 7 | 19,200 |
| 40 | 3.8% | 24 h | 1.5 | 5 | 17,600 |
| 40 | 3.8% | 1 h | 0.1 | 1 | 14,400 |
| 200 | 3.8% | 75.7 h | 24.0 | 36 | 42,400 |
| 200 | 3.8% | 24 h | 7.6 | 15 | 25,600 |
| 400 | 3.8% | 75.7 h | 47.9 | 65 | **65,600** |
| 400 | 3.8% | 24 h | 15.2 | 25 | 33,600 |
| 400 | 1.0% | 24 h | 4.0 | 9 | 20,800 |
| 400 | 3.8% | 1 h | 0.6 | 3 | 16,000 |

What the model shows:

- At today's volume, a Sentinel needs about **20,000–22,000 USDC.e** to vote reliably. That is 25–28 bonds.
- At 10 times today's volume, with today's ruling times, it needs about **66,000 USDC.e**. With the bond unchanged, capital scales linearly with volume × dispute rate × ruling time.
- Shortening rulings from about 3 days to 1 day roughly halves the dispute component. Near-instant resolution removes it.
- The bond size multiplies everything. At a 10 times smaller bond (80 USDC.e), the 400-requests-a-day, 75.7 h case needs about 6,600 USDC.e.

## 4.4 What the Capital Buys

- **Slash exposure:** 0.40 USDC.e per vote out of an 800 USDC.e bond, so **0.05% of the bond is at risk**. All-time slashes total 40 USDC.e, against 4.79M USDC.e of bonds deposited and returned.
- _Inference:_ in the current dry run, the bond secures nothing that a 0.40 USDC.e bond would not. Its only effect is to limit how many requests a Sentinel can vote on at once. That makes it a participation tax, not security.
- Holding 800 USDC.e locked during a dispute is especially hard to justify, since at most 0.40 of it can be slashed. Releasing everything above the slash amount at freeze would remove the dispute component of the capital need under the current terms.

## 4.5 Cost Compared with Income

| Item | Value (top Sentinel, per year) |
| --- | --- |
| Capital required (§4.3, today) | about 20,000–22,000 USDC.e |
| Opportunity cost at an **assumed** 5% stablecoin yield | about 1,000–1,100 USDC.e |
| Fee income (BlockSec, last 30 d annualized: 164.6 × 12.2) | about 2,000 USDC.e |
| SAFE grant (15,385 SAFE × 26 periods × 0.06) | about 24,000 USDC |
| Gas (all Sentinels, all lifecycle transactions, all time) | about 0.02 xDAI in total |

- Without the grant, the capital cost alone takes about half of fee income, before infrastructure and staffing.
- Realized APRs of over 1,000% on the dashboard come from grants and only cover locked bonds. They do not reflect the capital needed to vote on every request.

## 4.6 Operational Cost

Gas is not a cost driver on Gnosis Chain: the median effective gas price is 21 wei. The operational cost is complexity and failure modes:

- **Transactions per request.** Each request takes a separate `approve` of exactly 800 USDC.e, then `commit`, `reveal` and `claim`. Sentinels also race to call `finalize`, and most of those calls revert. That is about 5 transactions per Sentinel per request, and `commit` and `reveal` each have to land within a 30-second window.
- **Stranded bonds.** Bonds can be stranded and need [manual recovery](../../sentinel-handbook.md#recovering-a-stranded-bond).
- **Balances.** Running out of bond token or gas silently stops participation, as with IntentGuard. Nothing in the protocol tells the operator.
- **Exposure.** Bond capital sits in a hot key, because the sentinel has no KMS support ([handbook](../../sentinel-handbook.md)). The capital needed for reliable participation (§4.3) raises the cost of a key compromise.
