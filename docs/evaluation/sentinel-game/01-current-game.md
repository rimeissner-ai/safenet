# 1. The Current Sentinel Game

This file describes the game as it runs in production today. It is taken from the deployed contract logic and the published economics, not from the intended design. Later files measure this game and evaluate it.

## Actors

| Actor | Role | How they are chosen |
| --- | --- | --- |
| Proposer / sponsor | Proposes a Safe transaction through `Consensus` and pays the request fee. | Anyone. |
| Sentinel | Assesses the transaction against the [Charter](https://github.com/safe-research/safenet-charter/blob/main/Safenet_Arbitration_Charter.md) and posts a bond-backed `secure`/`insecure` vote. | Permissioned. SafeDAO approves the set, and governance calls `addSentinel`, which takes effect after a 3-day delay. There are 4 named Sentinels plus 1 enrolled address that has never voted (see [participation](./02-participation.md)). |
| Security Council (arbitrator) | Rules on split votes. | SafeDAO appoints it as a Safe on Gnosis Chain (`0xc89A…8348`). |
| Validators | Sign a FROST attestation for approved requests. | Permissioned, 4 operators. |
| SafeDAO governance | Sets the fee, bond and slash multipliers, DAO fee share and the Sentinel set. | Governance Safe `0x9D02…6127`. |

## Parameters (Aegis, Gnosis Chain)

Source: [`contracts/.env.aegis.sample`](../../../contracts/.env.aegis.sample), confirmed by the [network revenue dashboard](https://dune.com/safe/safenet-network-revenue) ("Fee terms", unchanged since 14 Oct 2026). Gnosis Chain produces a block about every 5 s.

| Parameter | Value | Effective value |
| --- | --- | --- |
| Request fee | `400000` (USDC.e, 6 decimals) | 0.40 USDC.e |
| Bond multiplier | 2000 | **800 USDC.e per Sentinel per vote** |
| Slashing multiplier | 1 | **0.40 USDC.e** (equal to the fee) |
| DAO fee share | 0 | 0% |
| Commit window | 6 blocks | about 30 s |
| Reveal window | 6 blocks | about 30 s |
| Arbitration timeout | 483,840 blocks | about 28 days |
| Governance delay | 51,840 blocks | about 3 days |

The bond-to-slash ratio is 2000:1. [SEP 56](https://snapshot.org/#/s:safe.eth/proposal/0x9d226d025170ec4c56adc53dd77dda851da75c712757122c70dea965003278c4) calls the 0.40 slash a dry run until the end of 2026, and the [roadmap](https://docs.safefoundation.org/safenet-aegis/what-is-safenet/roadmap) plans to revisit slashing in Q1 2027.

## Request Lifecycle

```mermaid
flowchart LR
	posted["postRequest<br/>(fee escrowed)"] --> commit["commit<br/>(800 bond locked)"]
	commit --> reveal["reveal<br/>(vote + reason)"]
	reveal --> finalize{finalize}
	finalize -->|"only secure votes"| approved["RESOLVED_APPROVED<br/>→ validators attest"]
	finalize -->|"only insecure votes"| denied["RESOLVED_DENIED"]
	finalize -->|"no reveals"| timeout["TIMED_OUT<br/>fee refunded"]
	finalize -->|"both sides"| frozen["FROZEN<br/>(arbitration, ≤ 28 d)"]
	frozen -->|"Council rules"| ruled["RESOLVED_*<br/>never attested"]
	frozen -->|"out of scope / timeout"| timeout
```

- **Votes are counted without a quorum.** [`SentinelOracleRequest.finalize`](../../../contracts/src/libraries/SentinelOracleRequests.sol) resolves a request as soon as at least one side is established and the other side is empty. One revealed `secure` vote with nobody opposing produces `OracleResult(approved = true)`. Validators then attest it ([`crates/validator/src/state/sign.rs`](../../../crates/validator/src/state/sign.rs), `handle_oracle_result`), and no minimum number of votes is checked anywhere.
- **Any split blocks the transaction.** A frozen request is never attested, whatever the ruling (Charter Article I; [transaction lifecycle](../../transaction-lifecycle.md)). The proposer has to propose again in a later epoch or use the escape hatch.
- **Sentinels can attach evidence.** The `reason` revealed with a vote is part of the commitment. Since commit `8f048de` (Sentinel Ruling Context, 16 Dec 2026), it can carry up to 1024 bytes of engine-supplied context after the rule ID. This is the only evidence channel from Sentinels to the Council. It is optional, and the reference engine does not yet fill it.

## Payoffs per Request

All values are for one Sentinel and come from `calcFeeReward`, `slashAmountFor` and `resolveDispute` in [`SentinelOracleRequests.sol`](../../../contracts/src/libraries/SentinelOracleRequests.sol). `f` = 0.40 USDC.e, `s` = 0.40 USDC.e, and `k` = the number of Sentinels on the winning side.

| Outcome | Revealed with the winning side | Revealed with the losing side | Committed, not revealed | Did not commit |
| --- | --- | --- | --- | --- |
| Unanimous (approve or deny) | +f/k | n/a | −s | 0 |
| Dispute, Council rules | +f/k | −s | −s | 0 |
| Dispute, out of scope or timed out | 0 (bond returned) | 0 (bond returned) | −s | 0 |
| Nobody revealed | 0, fee refunded to sponsor | n/a | 0 | 0 |

How the money moves in a ruled dispute: the losers' slash (`losers × s`) first refunds the sponsor's fee. Any remainder goes to the protocol funds receiver. The winners still receive the full fee from escrow. The sponsor therefore pays nothing for a disputed request, and the losing Sentinel pays the winners.

## SAFE Grants

Source: [economics overview](https://docs.safefoundation.org/safenet-aegis/economics/overview).

- Each genesis Sentinel can receive up to 400,000 SAFE over 12 months from 13 Oct 2026. Grants are paid in two-week periods, at most about 15,385 SAFE per period.
- A Sentinel qualifies for a period only if it reaches about **75% transaction participation** in that period. Below that it keeps its fee share but gets no grant. Forfeited grants are not redistributed.
- How participation is scored is defined in the grant scoring script, [`safenet-staking-scripts`](https://github.com/safe-fndn/safenet-staking-scripts/blob/main/src/data/sentinels.ts):
  - **Participation = the Sentinel's valid `Revealed` events ÷ every `NewRequest` posted in the period.** Periods are bounded by block timestamps.
  - The denominator is the same for every Sentinel. It includes requests nobody committed to and requests that ended in a timeout, and it doesn't check whether the Sentinel was active.
  - A reveal counts toward the period of its request, but only if it lands by the period's settlement time.
  - A commit without a reveal, or a reverted commit, adds nothing.
  - Approve and deny reveals count the same, and losing an arbitration doesn't reduce participation. Correctness never enters the score.
  - The threshold comparison, the grant amount and the coverage requirement are not in this script. They are documented only in prose on the economics page.
- The documented conditions do not mention correctness or arbitration outcomes.
- At the assumed **SAFE price of 0.06 USDC**, a full period grant is about **923 USDC**, or about 24,000 USDC a year.
- For comparison, BlockSec, the top fee earner, earned 89.23 USDC.e in fees in the period from 10 to 23 November. Grants are about 90% of Sentinel income.
- Grants are distributed through a Reality.eth-gated Merkle distribution that settles about 8 days after it is proposed. Amounts above the KYC thresholds are withheld until KYC is complete. At 0.06 USDC per SAFE, those thresholds are not reached.

## Arbitration

Source: [Charter](https://github.com/safe-research/safenet-charter/blob/main/Safenet_Arbitration_Charter.md) Articles II, III, V and VI.

- The Council rules `secure` or `insecure`, or declines a case as out of scope. If it does not rule within 4 weeks, anyone can time the case out. A timed-out case returns all bonds and refunds the fee.
- No party has a duty to gather or submit evidence (§3.4). The Council collects admissible evidence itself, then publishes a written rationale for each case. The rationale states the network, Charter version, rules and precedent applied, material evidence, recusals and reasoning (§5.2).
- When admissible evidence is evenly balanced, the Council rules `insecure` (§3.8).
- Rulings are final and act as rebuttable precedent. Only SafeDAO can codify precedent into a new Charter version.
- The Charter's stated long-term aim is to "reduce manual Council load and enable programmatic arbitration for clear cases" (Article I).
- Rules R-4.0 to R-4.2 are deterministic. Rules R-4.3 to R-4.6 (value target, authorization target, excessive approval, malicious target) require judgement.
