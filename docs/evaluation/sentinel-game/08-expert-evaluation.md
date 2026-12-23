# 8. Where an In-Depth Expert Evaluation Is Needed

This baseline is enough to rank the weaknesses. It is not enough to choose a replacement design. The questions below need specialist input before or during the follow-on project. They are ordered by how strongly they block design decisions.

| # | Area | Expertise | Why it needs an expert | Inputs from this baseline |
| --- | --- | --- | --- | --- |
| E1 | **Arbitration design** (optimistic or escalation games, appeal layers, juries such as Kleros or UMA, automatic rulings for deterministic rules) | Mechanism design, on-chain dispute resolution | Arbitration is the main pain point (W1, W2). The options trade latency, cost and capture resistance against each other, and the right trade-off depends on the adversary model. Incentive compatibility of escalation games (bond sizing per round, appeal fees, how stake attracts attackers) needs formal analysis. | [Disputes](./03-disputes-and-arbitration.md), [capital model](./04-bonding-capital-and-cost.md) |
| E2 | **Bond and slash sizing** | Crypto-economics / game theory | Bonds are sized at 2000 × the fee, which matches neither the value at risk (the Safe's assets) nor the slash (1 × the fee). The right size depends on what an attacker could gain from a false `secure` and how detectable that is. This needs a threat model per transaction class. | [§4](./04-bonding-capital-and-cost.md), W4 |
| E3 | **Accountability for unanimous outcomes** (challenge windows, random audits, fraud proofs, correlated-error penalties) | Mechanism design, security operations | Today, a unanimous outcome is final even when one Sentinel decided it alone, and it is never revisited (W3). Whether a challenge game can be funded and made fast enough without blocking honest users is an open design question. | [§5.6](./05-incentives.md#56-unanimous-outcomes-are-never-checked) |
| E4 | **Reward design after the grant** (fee level, quorum incentives, rewards for correct dissent) | Token economics | Grants make up about 90% of income and end in Oct 2027. Pricing a fee that covers operations plus capital cost, and that is competitive for Safe users, needs market input. | [§5.1–5.4](./05-incentives.md) |
| E5 | **Evidence standards for automatic rulings** | Smart-contract security analysts, ideally existing Sentinels | Deciding which Charter rules (R-4.0–R-4.2 are deterministic, R-4.3–R-4.6 need judgement) could be ruled from machine-verifiable evidence, such as simulations or traces committed with the vote, requires security domain expertise and a review of the 91 past rulings. | Ruling history ([§3](./03-disputes-and-arbitration.md)) |
| E6 | **Legal and regulatory view of permissionless participation and slashing** | Legal counsel | Opening the Sentinel set and slashing third-party capital touches KYC/AML (already required for grants), and could raise securities or insurance questions. The Council's liability for rulings also changes if they become programmatic. | Grant KYC terms ([§1](./01-current-game.md#safe-grants)) |
| E7 | **Formal verification of the revised oracle** | Formal methods (Certora, already used for this repository) | Any new dispute or slashing state machine has to keep the current invariants: bonds are always claimable, fees are conserved, and there is no permanent freeze. | `certora/` specs |

## Suggested Order

1. Start **E1** and **E5** together. Classifying past rulings tells E1 how many disputes could be settled automatically.
2. Run **E2** and **E3** jointly. Bond sizing and accountability for unanimous outcomes are two sides of the same threat model.
3. Run **E4** once the dispute and bond design is fixed, because it determines the capital cost that the fee has to cover.
4. Run **E6** and **E7** before deployment.
