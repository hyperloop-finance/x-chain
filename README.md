# Hyperloop X Chain

**Design proposal for an Ethereum Layer 2 built with Arbitrum technology.**

[Awakening contracts](https://github.com/hyperloop-finance/awakening-contracts) · [Option Market research](https://github.com/hyperloop-finance/option-market) · [Hyperloop Finance](https://www.hyperloop-fi.xyz/)

Hyperloop is evaluating whether a dedicated execution environment would improve the settlement of fixed-maturity loans and their matching puts. The first question is how the system would handle many loans reaching maturity at once.

X Chain is in the planning stage. This repository contains no chain implementation or network deployment. The current Awakening application runs on [Arbitrum Sepolia](https://app.hyperloop-fi.xyz/markets) and [Robinhood Chain Testnet](https://app.hyperloop-fi.xyz/robinhood/markets).

## Proposed design

The starting point is an EVM-compatible L2 that settles to Ethereum. [Robinhood Chain](https://docs.robinhood.com/chain/) provides an architectural reference for using Arbitrum technology to build an independent network. This reference implies no partnership or endorsement.

| Area | Design question |
| --- | --- |
| Lending | Can the existing Awakening contracts and EIP-712 offers work with a new chain ID and independently verified deployments? |
| Options | How would a loan identify its hedge and confirm that proceeds are available before final settlement? |
| Bridging | Which collateral and loan assets are canonical, and how would withdrawals work during a settlement window? |
| Availability | How can borrowers submit repayments during sequencer downtime or delayed data publication? |
| Governance | Who may upgrade contracts, pause new loans or change oracle and bridge settings? |

## Evaluation plan

1. Measure costs and confirmation times for the existing loan lifecycle on the two testnets.
2. Compare the results with a local Arbitrum-based prototype under the same workload, including a burst of maturities.
3. Test delayed oracle updates, unavailable option proceeds, sequencer outages and bridge delays.
4. Publish the trade-offs, security assumptions and operating costs before deciding whether to launch a dedicated testnet.
