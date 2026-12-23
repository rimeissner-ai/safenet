# 5. How Incentives Shape Sentinel Behavior

This file applies the payoffs from [the current game](./01-current-game.md#payoffs-per-request) to the measured behavior. Each finding shows what we observe and labels what is inference.

## 5.1 Grants Dominate; Fees Barely Matter

| Income source (one Sentinel, one two-week period)         | Value            |
| --------------------------------------------------------- | ---------------- |
| Full SAFE grant (15,385 SAFE × 0.06 USDC)                 | about 923 USDC   |
| Fees, best Sentinel (BlockSec, 10–23 Nov 2026)            | 89.23 USDC.e     |
| Fee per vote on the winning side (0.40 / k, with k = 2–4) | 0.10–0.20 USDC.e |

- Fees are about 10% of what an active Sentinel earns. The network collected 1,025 USDC.e in fees in total ([revenue dashboard](https://dune.com/safe/safenet-network-revenue)), against 4 × up to 400,000 SAFE (about 96,000 USDC a year) in grants.
- Behavior is therefore driven by the grant rules. Fee levels and slash levels drive it much less.
- Once grants end on 13 Oct 2027, fees at current volume (451 USDC.e in the last 30 days) pay about 5,500 USDC.e a year, shared by all Sentinels. That is not enough to run a Sentinel, let alone tie up bond capital.

## 5.2 The 75% Threshold Is a Cliff

The marginal value of a vote depends on where a Sentinel stands relative to the threshold:

- **Near the threshold**, each extra vote is worth roughly the grant divided by the votes needed. At 38 requests a day, that is 923 / (0.75 × 14 × 38) ≈ **2.3 USDC per vote**, more than 10 times the fee.
- **Comfortably above or hopelessly below the threshold**, a vote is worth only the fee, 0.10–0.20 USDC.e.

The data fits this picture:

- BlockSec and Candide stay above the threshold, at 84–92% all-time participation. Both receive the full grant (46,153.85 SAFE published each).
- OpenCover (46%) and IntentGuard (11%) have received no grant (0 SAFE published). Since then, their participation has fallen to 0% over the last 7 days. OpenCover has confirmed that it stopped because SAFE rewards did not cover its expenses. Once the grant is out of reach, the remaining incentive is too small to keep voting.
- The score counts reveals only. Whether the vote was right, or survived arbitration, makes no difference (§5.4, §5.6).
- _Inference:_ the cliff drives Sentinels to the extremes, either just above 75% or close to 0%. A participation-proportional grant, or one with a smoother taper, would keep a partly available Sentinel contributing.

## 5.3 Bond Capital Is What Actually Limits Participation

Abstaining is free under the protocol. The 75% grant threshold makes it costly, but only if the Sentinel can afford to vote. The grant score's denominator is every request in the period, so a request missed for lack of free bond capital counts against the Sentinel exactly like one it chose to skip ([§1](./01-current-game.md#safe-grants)). Here, affording to vote means having 800 USDC.e of free balance per concurrent commitment.

- IntentGuard: 1,162 commits reverted with `ERC20: transfer amount exceeds balance`. Its available and locked bond balances are both 0.
- OpenCover: 0 available and 0 locked now, and no commits since 8 Dec. It stopped for economic reasons (§5.2), not because it ran out of capital.
- So 2 of the 4 active Sentinels are currently unable or unwilling to fund bonds. [Capital and cost](./04-bonding-capital-and-cost.md) quantifies how much capital continuous participation needs.

This produces a feedback loop:

1. A dispute locks the bond of every Sentinel that voted on it until the Council rules (median 28.6 h, up to 280.8 h).
2. While bonds are locked, an under-capitalized Sentinel cannot commit to new requests.
3. Missed requests push it below 75%, and it loses the period's grant, about 923 USDC.

A single dispute can therefore cost a Sentinel far more through lost grant than through the 0.40 slash, even when that Sentinel voted correctly. This matches what operators report: high bonds combined with long arbitration is their main pain point.

## 5.4 Dissent Is Expensive and Barely Rewarded

For a Sentinel that suspects a problem its peers might miss:

|  | Vote with the expected majority | Dissent (and be right) |
| --- | --- | --- |
| Fee | +f/k now (0.10–0.20 with k = 2–4) | +f/k_win after the ruling (up to the full 0.40 as a lone dissenter); each Sentinel on the losing side is slashed 0.40 |
| Capital | Released in about 1 minute | Locked for days |
| Grant risk | none | Can fall below the 75% threshold (§5.3) |
| Transaction outcome | Attested (if secure) | Never attested, whatever the ruling |

- Fees reward voting with the final outcome. Unanimity sets the outcome when all voters agree, and the Council's ruling sets it when they split. In a ruled dispute, only the side the ruling confirms receives the fee, and the losers' slash pays for the sponsor's refund. A lone dissenter whose position the Council confirms earns at most 0.40 instead of 0.10–0.20, so the extra reward for catching what others missed is about 0.20–0.30 USDC.e.
- That reward is tiny next to what dissent puts at risk: capital locked for days, a possible lost grant (§5.3), and a 0.40 slash if the Council disagrees. Dissenting is rational only if the Sentinel also cares about the outcome for its own sake, such as reputation or mission.
- _Inference:_ this pushes Sentinels to converge on the reference engine's verdict and to avoid judgement calls that depart from it. It also weakens the diversity argument for having several Sentinels. If engines are correlated, a unanimous outcome may reflect one shared verdict rather than several independent ones, and unanimous outcomes are never revisited (§5.6).
- Ambiguity works the other way. Under Charter §3.8, evenly balanced evidence is ruled `insecure`. Once a Sentinel does dissent, an `insecure` vote has the better odds in arbitration. This favours blocking over approving, which is safe but hurts liveness.

## 5.5 Blocking Is Nearly Free

- One `insecure` vote against any number of `secure` votes freezes the request. The transaction is then never attested.
- In the worst case, the dissenter loses 0.40 USDC.e (when the Council rules secure) and has 800 locked for the duration of the arbitration.
- In 59 of the 91 rulings so far, the Council ruled `secure`. In each of those, at least one Sentinel had blocked a transaction that the Council judged secure, and the Safe owner had to propose it again or use the escape hatch.
- _Inference:_ the slash is too small to deter griefing or careless blocking. It also does not compensate the user who was blocked. The sponsor gets a refund, but the transaction is delayed.

## 5.6 Unanimous Outcomes Are Never Checked

- A unanimous request is final. No challenge window, sampling or audit exists. By design, a unanimous outcome is the right outcome, and the Council only steps in when Sentinels split. That works when several independent Sentinels vote, but nothing requires a minimum number of them, and nothing revisits a unanimous outcome afterwards. The risk is a unanimous outcome that rests on one or two voters (see below). The grant does not depend on the outcome at all.
- There is no quorum. In the last 30 days, 115 of 1,128 requests (10%) were decided by a **single** Sentinel's vote, and 69 (6%) got no valid vote at all ([sentinels dashboard](https://dune.com/safe/safenet-sentinels)). A secure vote from one Sentinel is enough for validators to attest.
- _Inference:_ the security assumption is "at least one honest and competent Sentinel votes on each request". The protocol does not enforce it; it holds only as long as participation holds. Today the guard is not bound to any Safe, so a wrong attestation has no on-chain effect yet. This becomes the top risk once Safes rely on the guard.

## 5.7 Arbitration Cost Falls on the Council

- A ruled dispute is fee-neutral for the sponsor, a small transfer from the losing Sentinel to the winning ones, and unpaid work for the Council.
- The Council collects evidence and writes a rationale for each case (Charter §3.4, §5.2), and nothing in the protocol funds this work.
- The Sentinel that caused the dispute is not required to submit its evidence. Revealed context since `8f048de` is optional and unused so far.
- _Inference:_ the party with the cheapest access to evidence (the dissenting Sentinel, whose engine flagged the transaction) supplies none. The party with the most expensive access (the Council) supplies all of it.
