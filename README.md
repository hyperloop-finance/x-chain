# Hyperloop X Chain

**A proposed Ethereum L2 for loans, options, spot and perpetuals, with a roadmap for post-quantum security.**

[Hyperloop Finance](https://github.com/hyperloop-finance) · [Awakening contracts](https://github.com/hyperloop-finance/awakening-contracts) · [Option Market](https://github.com/hyperloop-finance/option-market)

## Why a dedicated chain?

An Awakening loan and its protective put expire together. A collar loan adds a call with the same expiry. If the loan settles before either option pays, the funds may arrive too late to cover the debt.

X Chain would give these contracts a shared settlement process. The first design question is whether the chain can finalize the expiry price, collect option proceeds and settle each loan in the right order when many positions mature at once.

## Proposed architecture

The starting point is an EVM-compatible Layer 2 built with Arbitrum technology and settling to Ethereum. [Robinhood Chain](https://docs.robinhood.com/chain/) is an architectural reference.

| Component | Design goal |
| --- | --- |
| Lending | Carry Awakening’s fixed-term loans and per-loan option records onto the L2. |
| Option Market | Record the reserve backing each option and make funded proceeds available for settlement. |
| Spot and perpetuals | Let traders match hedges to positions while accounting for differences in expiry, margin and funding. |
| Settlement | Define the order of price finalization, option payouts, debt repayment and collateral release. |
| Chain operations | Specify bridge assets, withdrawal paths, sequencer outage procedures and upgrade authority. |

## Post-quantum security

The goal is to let users migrate to post-quantum signatures without losing control of collateral or disrupting outstanding loans. We plan to evaluate three areas.

| Area | Proposed work |
| --- | --- |
| Accounts and recovery | Evaluate standardized signatures such as [ML-DSA (NIST FIPS 204)](https://doi.org/10.6028/NIST.FIPS.204) for account authorization, key rotation and recovery. |
| Signed orders | Test a transition period requiring both conventional and post-quantum signatures. Define how open offers are cancelled or re-signed when an account migrates. |
| Infrastructure | Map which signatures secure bridges, price feeds, sequencer operations and upgrades. Document dependencies on Ethereum and external systems. |

Post-quantum account signatures alone would leave other parts of the system dependent on their existing security assumptions. X Chain has no deployed network or implemented post-quantum protection.

## Evaluation plan

1. Benchmark batches of loan and option expiries against the existing Awakening testnet workflow.
2. Test delayed oracle updates, unavailable option proceeds, sequencer outages and bridge delays.
3. Measure signature size, verification cost and transaction throughput for each proposed account design.
4. Publish migration requirements, remaining dependencies and operating costs before deciding whether to launch a dedicated testnet.

Awakening currently runs on [Arbitrum Sepolia](https://app.hyperloop-fi.xyz/markets) and [Robinhood Chain Testnet](https://app.hyperloop-fi.xyz/robinhood/markets) with simulated option protection.
