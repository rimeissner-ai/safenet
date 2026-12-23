# 3. Disputes and Arbitration

Sources: [Safenet Arbitration dashboard](https://dune.com/safe/safenet-arbitration), and a full extraction of `SentinelOracle` (`0x4F61…1d03`) logs from Gnosis Chain covering blocks 48,752,182–49,835,583 (14 Oct 2026 to 17 Dec 2026 12:37 UTC). The ruling texts are taken from the `DisputeResolved` events. Both sources agree on the 95 disputes, the 91 rulings (59 secure, 32 insecure) and the 4 open cases.

## 3.1 Frequency

| Window       | Requests | Disputes | Rate                  |
| ------------ | -------- | -------- | --------------------- |
| All time     | 2,561    | 95       | 3.7%                  |
| Last 30 days | 1,128    | 38       | 3.4% (about 9 a week) |
| Last 7 days  | 258      | 5        | 1.9%                  |

- On individual days the rate reaches 14–16% (9 Nov: 7 of 49; 14 Nov: 6 of 38).
- No case has been declared out of scope or timed out. The Council has ruled on every case.

How the votes split:

| Approve – deny | Ruled secure | Ruled insecure | Open |
| -------------- | ------------ | -------------- | ---- |
| 1 – 1          | 25           | 22             | 4    |
| 2 – 1          | 26           | 1              |      |
| 1 – 2          | 4            | 8              |      |
| 3 – 1          | 3            |                |      |
| 1 – 3          |              | 1              |      |
| 2 – 2          | 1            |                |      |

More than half of all disputes (51 of 95) came from requests where only two Sentinels voted and they disagreed. Of the 43 disputes that had a majority, the Council sided with it in 38.

## 3.2 Handling Time (Freeze to Ruling)

|              | Ruled cases | Median | Mean   | p90   | Max              |
| ------------ | ----------- | ------ | ------ | ----- | ---------------- |
| All time     | 91          | 28.6 h | 45.0 h | 94 h  | 280.8 h (11.7 d) |
| Last 30 days | 34          | 54.2 h | 75.7 h | 131 h | 280.8 h          |

Handling time got slower over the period. The 30-day median is almost twice the all-time median.

How long rulings took:

| Time to ruling | under 6 h | 6–24 h | 24–48 h | 48–96 h | over 96 h |
| -------------- | --------- | ------ | ------- | ------- | --------- |
| Rulings        | 15        | 23     | 24      | 20      | 9         |

Rulings follow office hours:

- Every ruling was submitted between 04:00 and 17:59 UTC.
- Only 1 of 91 rulings fell on a weekend.
- Median handling time by the weekday the case was frozen: Monday 19 h, Tuesday 25 h, Wednesday 24.5 h, Thursday 34 h, **Friday 71 h**, Saturday 50.5 h.
- Cases frozen between 18:00 and 23:59 UTC took a median of **64 h**. Cases frozen between 06:00 and 17:59 UTC took about 25 h.
- Rulings were submitted from three signer addresses, one of which sent 76 of the 91. Submitting rulings depends on very few people.

After a ruling, Sentinels claim within seconds. The ruling itself is the bottleneck.

## 3.3 What Is Disputed

Each ruling's rationale cites the rule it rests on. By the first rule cited:

| Rule | Type | Rulings | Secure | Insecure |
| --- | --- | --- | --- | --- |
| R-4.3 Value-target manipulation | judgement | **67 (74%)** | 46 | 21 |
| R-4.5 Excessive approval | judgement | 7 | 2 | 5 |
| R-4.4 Authorization target | judgement | 5 | 4 | 1 |
| R-4.6 Malicious target | judgement | 6 | 5 | 1 |
| R-4.1 Settings change | deterministic | 5 | 1 | 4 |
| R-4.0 Network / Safe validity | deterministic | 1 | 1 | 0 |

- 85 of 91 rulings (93%) concern the rules that require judgement. Most are R-4.3, whether a recipient is in the "expected target set". The most common precedent tags support this: `erc20-approval`, `expected-target-set`, `multisend-call-only`, `erc20-transfer` and `novel-recipient`.
- Every rationale is a structured document: a precedents header with tags and a summary, then the Safe, network, Charter CID, evidence with block numbers and code hashes, and the reasoning. The median length is 1,782 characters and the maximum 4,471. Each one requires the Council to collect evidence on chain.
- _Inference:_ the six disputes under deterministic rules could have been settled by a program. The R-4.3 cases repeat a few transaction patterns that precedent already covers. A codified precedent, or a requirement that the dissenting Sentinel commit evidence, would cut many of these cases. Classifying all 91 cases is a recommended first step for the follow-on project ([expert evaluation E5](./08-expert-evaluation.md)).

## 3.4 Who Is on the Losing Side

| Sentinel | Disputes won | Disputes lost | Lost voting `secure` (false negative) | Lost voting `insecure` (false positive) | Losses / valid reveals |
| --- | --- | --- | --- | --- | --- |
| BlockSec | 29 | 62 | **29** | 33 | 2.6% |
| Candide | 57 | 21 | 3 | 18 | 1.0% |
| IntentGuard | 13 | 12 | 0 | 12 | 4.4% |
| OpenCover | 35 | 2 | 1 | 1 | 0.2% |

- **False negatives (a `secure` vote on a transaction ruled insecure):** 33 times, a Sentinel voted `secure` on a transaction the Council ruled insecure. These were caught only because another Sentinel voted too, and voted the other way.
- **Single-vote approvals:** 291 approved requests (15% of all approvals) had **only one** valid vote: 224 by BlockSec and 67 by Candide. In the last 30 days there were 93 such approvals. These were attested without any second opinion.
- **Rough estimate of insecure transactions attested:** BlockSec's measured false-negative rate when a second Sentinel was present is about 1.5% (29 losses out of roughly 1,900 `secure` votes). Applied to its 224 lone approvals, that suggests about **3 transactions that the Council would rule insecure may have been attested**.
  - This is a rough estimate and has not been verified. It assumes a lone vote is as accurate as a contested one.
  - It has no on-chain effect today, because no `SafenetGuard` is bound to a Safe yet.
- **False positives (an `insecure` vote on a transaction ruled secure):** 64 times, a Sentinel blocked a transaction that the Council ruled secure. Each such transaction stayed unattested even after the ruling.

## 3.5 Assumptions Under Strain

| Assumption | Holds? | Evidence |
| --- | --- | --- |
| Disputes are rare enough to rule on by hand | **Holds today, but straining** | About 9 cases a week, and handling time doubled over the last 30 days. Office-hours rulings add 2–3 days to cases frozen on Fridays and in the evening. |
| A split shows genuine ambiguity | **Partly** | 74% concern a single principle-based rule, often in patterns precedent already covers. |
| The Council gets the evidence it needs from the protocol | **No** | No Sentinel evidence existed before `8f048de`, and Sentinels still do not supply it. The Council collects it itself for every case. |
| A unanimous vote reflects several independent assessments | **Not always** | 15% of approvals had only one vote. Individual Sentinels voted `secure` 33 times where the Council later ruled `insecure`, so a single vote is a weak basis for an outcome. |
| A ruling finishes the job | **No** | No disputed transaction is ever attested. In 59 of 91 cases the Council ruled secure, and the user still had to propose again. |
