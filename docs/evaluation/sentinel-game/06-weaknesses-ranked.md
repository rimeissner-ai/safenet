# 6. Ranked Weaknesses

Each weakness is rated on its impact on **security** (a wrong verdict gets through or a right one is blocked), **participation** (Sentinels' ability and willingness to vote) and **scalability** (behavior at 5–10 times today's volume). The overall rank weighs the measured strain today together with what goes wrong first as volume grows or once Safes bind the guard.

**Ratings:** H = high, M = medium, L = low.

| Rank | Weakness | Security | Participation | Scalability | Evidence |
| --- | --- | --- | --- | --- | --- |
| **W1** | Arbitration is manual and the Council gathers all evidence | M | H | **H** | [§3.2](./03-disputes-and-arbitration.md#32-handling-time-freeze-to-ruling), [§3.3](./03-disputes-and-arbitration.md#33-what-is-disputed) |
| **W2** | The full bond stays locked for the whole arbitration | L | **H** | **H** | [§4.1–4.3](./04-bonding-capital-and-cost.md) |
| **W3** | No quorum, and unanimous outcomes are never checked | **H** (latent) | M | M | [§2.2](./02-participation.md#22-per-request), [§3.4](./03-disputes-and-arbitration.md#34-who-is-on-the-losing-side) |
| **W4** | Bond and slash are sized without regard to risk | M | **H** | M | [§4.4](./04-bonding-capital-and-cost.md#44-what-the-capital-buys) |
| **W5** | Any split blocks the transaction for good; blocking is nearly free | M | L | M | [§5.5](./05-incentives.md#55-blocking-is-nearly-free) |
| **W6** | The grant cliff, plus income that depends on subsidies | L | **H** | M | [§5.1–5.2](./05-incentives.md) |
| **W7** | The permissioned set does not manage liveness | M | M | M | [§2.1](./02-participation.md#21-per-sentinel) |
| **W8** | Operational fragility of per-request bonding | L | M | L | [§4.6](./04-bonding-capital-and-cost.md#46-operational-cost) |

## W1. Arbitration Is Manual and the Council Gathers All Evidence

- **What we observe.**
  - There are about 9 disputes a week (3.4–3.8% of requests). The median ruling time rose from 28.6 h overall to **54.2 h in the last 30 days**, with p90 at 131 h and a maximum of 11.7 days.
  - Rulings happen only in office hours (04:00–18:00 UTC, almost never on weekends). Cases frozen on a Friday wait a median of 71 h.
  - Each ruling comes with a written rationale of about 1,800 characters, based on evidence the Council collects on chain itself.
  - 93% of disputes involve the judgement rules, and 74% involve R-4.3 alone, often in patterns precedent already covers.
  - No Sentinel has to supply evidence. The reveal context added in `8f048de` is optional and unused.
- **Why it matters.**
  - Council effort grows linearly with volume: at 10 times today's volume, that is roughly 90 cases a week.
  - Ruling time is also the main factor in W2's capital requirement.
  - The Council and its few signers are a single point of failure for liveness. Concentrating judgement in one place is also a capture risk.
- **What the follow-on project should do.**
  - Settle deterministic rules (R-4.0–4.2) by program.
  - Require dissenting Sentinels to commit evidence, such as a simulation trace or a precedent reference.
  - Codify recurring precedent so the engines converge.
  - Consider an escalation or optimistic layer before the Council ([E1](./08-expert-evaluation.md)).

## W2. The Full Bond Stays Locked for the Whole Arbitration

- **What we observe.**
  - Disputed bonds stay locked for a median of 26.7 h, and up to 280.8 h. Undisputed bonds are free within 36 s.
  - At its peak, one Sentinel had 10 bonds (8,000 USDC.e) locked in open disputes alone.
  - Reliable participation today needs about **20,000–22,000 USDC.e** per Sentinel. At 10 times the volume, with today's ruling times, it needs about 66,000.
  - IntentGuard's 1,162 reverted commits show that this constraint is real.
- **Why it matters.**
  - Operators name this, together with high bonds, as their biggest pain point.
  - Locked capital keeps a Sentinel from voting on new requests. Through the grant threshold (W6), it can then cost the Sentinel its grant.
  - In a dispute, at most 0.40 of the 800 locked can be slashed.
- **What the follow-on project should do.**
  - Release `bond − maxSlash` at freeze.
  - Size the bond held during a dispute to the maximum slash that can actually happen.
  - Cap the time a bond can stay locked independently of `ARBITRATION_TIMEOUT` (28 days).

## W3. No Quorum, and Unanimous Outcomes Are Never Checked

- **What we observe.**
  - One revealed `secure` vote with nobody opposing is enough for validators to attest.
  - **291 approvals (15%) had a single vote**, 93 of them in the last 30 days, and 6% of recent requests had no vote at all.
  - Sentinels voted `secure` on transactions the Council later ruled insecure 33 times. Those cases were caught only because a second Sentinel was present.
  - Extrapolating from that rate, about 3 transactions approved on a single vote may have been insecure. This estimate is rough and unverified.
  - A unanimous outcome is never revisited, even when a single vote decided it, and the grant does not depend on the outcome.
- **Why it matters.**
  - The network's safety rests on "at least one competent Sentinel voted and dissented", and the protocol does not enforce it.
  - Its impact is **latent today**, because no `SafenetGuard` is bound to a Safe. It becomes the top-ranked weakness once Safes rely on attestations to block execution.
- **What the follow-on project should do.**
  - Add a minimum quorum before attesting, so a request without quorum becomes "no reliable result".
  - Add an ex-post challenge or sampling audit for unanimous approvals.
  - Reward correct dissent ([E3](./08-expert-evaluation.md)).

## W4. Bond and Slash Are Sized Without Regard to Risk

- **What we observe.**
  - The bond is 2000 × the fee (800 USDC.e). The slash is 1 × the fee (0.40), so 0.05% of the bond is at risk.
  - Total slashed so far is 40 USDC.e.
  - Neither amount is linked to the value of the Safe transaction or to how much an attacker could gain from a false `secure`.
- **Why it matters.**
  - The bond's capital cost is high but provides no deterrence (W2).
  - Raising the slash as planned for 2027, while bonds stay locked for days, would make dissent even more costly (W5) unless W1 and W2 are fixed first.
- **What the follow-on project should do.**
  - Decide how the bond relates to deterrence: per-vote stake or pooled stake, and whether slashing scales with the value at risk.
  - Model the attacker's payoff ([E2](./08-expert-evaluation.md)).

## W5. Any Split Blocks the Transaction for Good; Blocking Is Nearly Free

- **What we observe.**
  - A frozen request is never attested. In 59 of 91 rulings the Council ruled secure, and the user still had to propose again or use the escape hatch.
  - Sentinels have voted `insecure` on transactions later ruled secure 64 times.
  - A dissenting Sentinel risks at most 0.40 USDC.e.
  - Ambiguity is ruled `insecure` (Charter §3.8).
- **Why it matters.**
  - Liveness and user experience suffer.
  - A careless or malicious Sentinel can delay any Safe transaction at almost no cost.
  - The protocol works against honest dissenters (§5.4) while doing nothing to stop careless ones.
- **What the follow-on project should do.**
  - Let a `secure` ruling, or a fast-track decision, lead to attestation.
  - Make the cost of blocking proportional to the delay it causes.

## W6. The Grant Cliff, Plus Income That Depends on Subsidies

- **What we observe.**
  - Grants (about 923 USDC per period at 0.06 per SAFE) make up about 90% of Sentinel income.
  - At current volume, fees alone come to about 5,500 USDC.e a year, shared by all Sentinels.
  - Because the 75% threshold is all-or-nothing, the two Sentinels below it have stopped voting altogether.
  - Grants end in Oct 2027.
- **Why it matters.**
  - Participation will collapse to whatever the fee can sustain once grants end.
  - In the meantime, the cliff turns a temporary shortage of capital or availability into zero participation.
- **What the follow-on project should do.**
  - Pay rewards in proportion to participation, possibly weighted by correctness.
  - Set a fee that covers operating and capital cost once W2 and W4 bring that cost down ([E4](./08-expert-evaluation.md)).

## W7. The Permissioned Set Does Not Manage Liveness

- **What we observe.**
  - 1 of 5 active addresses belongs to a test-phase Sentinel that never moved to production. It has never voted on any of 2,561 eligible requests and is still enrolled.
  - Two of the four named Sentinels have been at 0% for 7 days.
  - Adding or removing a Sentinel needs a SafeDAO vote plus a 3-day delay. Nothing deactivates a Sentinel automatically.
- **Why it matters.**
  - Effective redundancy can drop to 1–2 Sentinels without anyone noticing on chain, which feeds W3.
  - Onboarding through governance limits how fast the set can grow.
- **What the follow-on project should do.**
  - Decide whether entry should be open (stake-based) or kept curated.
  - Track liveness and deactivate Sentinels automatically.
  - Note that operator feedback says willing Sentinels exist. What keeps them active is economics: capital (W2, W4) and income (W6, which is why OpenCover left), not the permissioning itself.

## W8. Operational Fragility of Per-Request Bonding

- **What we observe.**
  - Each Sentinel sends about 5 transactions per request, including an `approve` per commit and many reverted `finalize` races.
  - Bonds can be stranded and need manual recovery.
  - Running out of bond token fails silently (IntentGuard).
  - Requests nobody committed to are never finalized, so 71 sponsor fees (28.4 USDC.e) were never refunded.
  - Bonds are held in a hot key without KMS support.
- **Why it matters.**
  - It raises the cost of running a Sentinel and causes participation losses that are hard to diagnose.
  - Gas itself is negligible on Gnosis Chain (about 0.02 xDAI in total).
- **What the follow-on project should do.**
  - Use deposited stake with internal accounting instead of a transfer per request.
  - Alert operators to low balances.
  - Elect a single finalizer.
