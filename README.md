# maze aka(pwvux)

**Independent Smart Contract Security Researcher | EVM & Solana**

_Breaking assumptions before they become vulnerabilities._

Independent security researcher focused on identifying vulnerabilities in smart contracts and DeFi protocols across EVM and Solana ecosystems.

My research centers on protocol logic, financial accounting, access control, state transitions, and economic attack vectors. I approach codebases adversarially, challenge security assumptions, and develop practical proofs of concept to demonstrate exploitable behavior and real-world impact.

**Trust God. Fuzz Code.**

## Competitive Audit Results

| Protocol                    | About                   | Platform  | Placement | Findings |                             Report                              |
| :-------------------------- | :---------------------- | :-------- | :-------: | :------: | :-------------------------------------------------------------: |
| Jupiter Lend                | Solana Lending Protocol | Code4rena | **10th**  | 2 Medium |  [Finding](https://code4rena.com/reports/2026-02-jupiter-lend)  |
| Monolith Stablecoin Factory | Stablecoin Accounting   | Sherlock  |     —     | 1 Medium | [Finding](https://audits.sherlock.xyz/contests/1212/voting/363) |
| Summer.fi Governance v2     | Governance              | Sherlock  |     —     | 1 Medium | [Finding](https://audits.sherlock.xyz/contests/1176/voting/365) |
| stNXM by EaseDeFi           | Liquid Staking          | Sherlock  |     —     | 1 Medium | [Finding](https://audits.sherlock.xyz/contests/1203/voting/212) |
| Index Fun Order Book        | DeFi Order Book         | Sherlock  |     —     | 1 Medium | [Finding](https://audits.sherlock.xyz/contests/1197/voting/101) |

**Jupiter Lend contest period:** February 12 – March 13, 2026.

### CodeHawks (maze)

In 2025, I placed in the top 10 twice and recorded **11 findings** (4 high, 3 medium, 4 low) across five CodeHawks contests.

| Date | Contest | Placement | Listed findings |
| :--- | :------ | :-------: | :-------------- |
| Apr 2025 | [Staking Part 2](https://codehawks.cyfrin.io/contests/cm8iwzzel0002jv03235nowd6) | **7th** | — |
| Feb 2025 | [Liquidity Management](https://codehawks.cyfrin.io/contests/cm6q1gbpq0000va6agddmgfn6) | 55th | 1 Low |
| Feb 2025 | [Core Contracts](https://codehawks.cyfrin.io/contests/cm5vbyum90000ffs0xblmb4gj) | 201st | 4 High, 3 Medium, 2 Low |
| Jan 2025 | [Aave DIVA Wrapper](https://codehawks.cyfrin.io/contests/cm5w96e2f000012k5n46wdw43) | **9th** | 1 Low |
| Jan 2025 | [Ignite](https://codehawks.cyfrin.io/contests/cm5krlfvj0002lwjwlvbhvxxr) | 18th | — |

<details>
<summary>View all 11 CodeHawks findings</summary>

| Contest | Severity | Finding |
| :------ | :------- | :------ |
| Liquidity Management | Low | [Incorrect Token Price Validation in KeeperProxy](https://codehawks.cyfrin.io/finding/cm9shfvr6000hla04pc7an3ue) |
| Core Contracts | High | [ZENO Token Redemption Returns Negligible USDC Amount Compared to Purchase Price](https://codehawks.cyfrin.io/finding/cmbvzxrt0000tkz04xvdlyntw) |
| Core Contracts | High | [Incorrect decimal handling in `Auction::buy()` leads to massive overpayment for ZENO tokens](https://codehawks.cyfrin.io/finding/cmbvzxru9000vkz04kz8ky9dj) |
| Core Contracts | High | [Ineffective Time-Weighted Average Implementation in Fee Distribution](https://codehawks.cyfrin.io/finding/cmbvzxuca004xkz04ecl2mo96) |
| Core Contracts | High | [Hardcoded Exchange Rate Leading to Incorrect Deposits and Redemptions](https://codehawks.cyfrin.io/finding/cmbvzxvzk008jkz044dtq19f7) |
| Core Contracts | Medium | [Liquidation Cannot Be Closed Even With Healthy Position Due To Strict Debt Check](https://codehawks.cyfrin.io/finding/cmbvzxt1q002nkz04jrht65bu) |
| Core Contracts | Medium | [There is no logic checking for RAACNFT price staleness before minting it](https://codehawks.cyfrin.io/finding/cmbvzxtd30037kz04itipljn4) |
| Core Contracts | Medium | [Flawed Boost Multiplier Calculation Always Yields Maximum Boost](https://codehawks.cyfrin.io/finding/cmbvzxvir007hkz04j2f7l8rk) |
| Core Contracts | Low | [Incorrect Timestamp Tracking in RAACHousePrice contract](https://codehawks.cyfrin.io/finding/cmbvzxuxq0069kz04gain2ra5) |
| Core Contracts | Low | [Inconsistent Voting Power Usage](https://codehawks.cyfrin.io/finding/cmbvzxxxc00dlkz04fvpj7pnx) |
| Aave DIVA Wrapper | Low | [Incorrect sequence of AaveDIVAWrapper constructor parameters](https://codehawks.cyfrin.io/finding/cm7gkeozz000291hbsul4hno1) |

</details>

## Selected Findings

| Protocol                    | Root Cause                                                                  | Impact                                                                                    |
| :-------------------------- | :-------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- |
| Monolith Stablecoin Factory | Debt write-off state is removed without reconciling the stablecoin backing. | Deleting a debt position can leave stablecoins circulating without corresponding backing. |
| Summer.fi Governance v2     | Token recall does not preserve the supply-to-backing relationship.          | Recalled balances can still contribute to unbacked xSUMR minting.                         |
| stNXM by EaseDeFi           | `extendDeposit()` does not correctly advance tranche tracking.              | The protocol can understate assets and report an inaccurate financial position.           |
| Index Fun Order Book        | Payment arithmetic loses precision during settlement.                       | Incorrect payment calculations can misprice or misallocate funds.                         |

## Research Focus

| Domain                  | Specialization                                                                                           |
| :---------------------- | :------------------------------------------------------------------------------------------------------- |
| **EVM Security**        | Solidity, Yul, execution flow, storage architecture, access control, and business logic vulnerabilities. |
| **Solana Security**     | Rust programs, account validation, signer authorization, PDA security, ownership, and CPI.               |
| **Lending Protocols**   | Collateral accounting, interest accrual, liquidation mechanisms, oracle dependencies, and insolvency.    |
| **DeFi Security**       | Asset flows, financial accounting, economic attack vectors, and protocol invariants.                     |
| **Exploit Development** | Threat modeling, adversarial testing, invariant analysis, and reproducible PoCs.                         |

## Research Methodology

| Stage                       | Approach                                                                              |
| :-------------------------- | :------------------------------------------------------------------------------------ |
| **01 — Reconnaissance**     | Map protocol architecture, critical instructions, dependencies, and trust boundaries. |
| **02 — Threat Modeling**    | Identify privileged actors, attacker capabilities, and implicit security assumptions. |
| **03 — Code Analysis**      | Trace execution paths, account relationships, state transitions, and asset movements. |
| **04 — Invariant Analysis** | Identify broken assumptions, accounting inconsistencies, and invalid protocol states. |
| **05 — Exploit Validation** | Develop reproducible proofs of concept demonstrating concrete security impact.        |
| **06 — Reporting**          | Document root cause, attack path, severity, impact, and remediation.                  |

## Current Research

Expanding research across EVM and Solana, with a primary focus on **Solana lending protocols**.

Current areas of investigation:

- Lending architecture and account relationships.
- Oracle manipulation and collateral valuation.
- Interest accrual and financial accounting.
- Borrowing, repayment, and liquidation mechanisms.
- Solana account validation, PDA security, and CPI interactions.

## Profiles

[![X · @pwvux](https://img.shields.io/badge/X-pwvux-000000?style=for-the-badge)](https://x.com/pwvux_eth)
[![Code4rena · pwvux](https://img.shields.io/badge/Code4rena-pwvux-7333CD?style=for-the-badge)](https://code4rena.com/@pwvux)
[![HackenProof · pwvux](https://img.shields.io/badge/HackenProof-pwvux-B43D00?style=for-the-badge)](https://hackenproof.com/hackers/pwvux)
[![Immunefi · pwvux](https://img.shields.io/badge/Immunefi-pwvux-2F80ED?style=for-the-badge)](https://immunefi.com/profile/pwvux/)
[![Sherlock · 0x97](https://img.shields.io/badge/Sherlock-0x97-1D5BFF?style=for-the-badge)](https://audits.sherlock.xyz/watson/0x97)
[![CodeHawks · maze](https://img.shields.io/badge/CodeHawks-maze-6D28D9?style=for-the-badge)](#codehawks-maze)

## Collaboration

Open to private audits, competitive audit collaborations, and focused DeFi security research. For private work, contact [maze on Telegram](https://t.me/pwvux).
