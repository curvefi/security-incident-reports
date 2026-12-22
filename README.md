# Curve Security Incident Reports

This repository documents security-related disclosures at Curve Finance. Vulnerability reports are mentioned in `disclosures/`.

# Curve Finance Bug Bounty Program

Curve offers rewards for original reports of smart contract bugs that put funds in live Curve contracts at risk. Send reports privately to [security@curve.finance](mailto:security@curve.finance). The program does not use a bounty platform.

If an attack is in progress, email the transaction hash first and the full report later.

> [!WARNING]
> AI is useful for finding bugs, but it does not make bounties easy money. The valuable reports Curve receives combine good use of AI with a lot of human effort. If an agent finds the bug and writes the email without your own thinking, the report will likely end up in junk.

## Bug Bounty Payout

The Curve Grants Council determines the final reward for each eligible report. The amounts below are guidelines. No payout is guaranteed.

Severity reflects the loss a bug could cause at current balances, how long funds could be frozen and whether they can be recovered. Likelihood depends on the capital, timing and other conditions an attack requires.

| Likelihood ↓ / Severity → | Low | Moderate | High |
| :-: | :-: | :-: | :-: |
| Almost Certain | $10,000 | $50,000 | $250,000 |
| Possible | $1,000 | $10,000 | $50,000 |
| Unlikely | $250 | $1,000 | $5,000 |

- **High**: substantial theft, irreversible loss or permanent freeze of funds, including a broken liveness condition.
- **Moderate**: a temporary freeze of funds, or loss of fees, yield or rewards.
- **Low**: a small or recoverable loss.

## In Scope

Live Curve smart contracts on every chain, as listed under [Contract Deployments](https://docs.curve.finance/developer/deployments), and the pools and markets created from them. The bug must exist in the deployed code.

## Out of Scope

- [Deprecated contracts](#deprecated-contracts).
- Issues that are already known, reported, documented or covered in an [audit](https://docs.curve.finance/user/security/audits).
- Frontend, API and infrastructure bugs that do not lead to a smart contract vulnerability.
- Third-party protocols, tokens and oracles.
- Attacks that need stolen keys, a malicious admin or a governance majority.
- Websites, apps, tokens or social accounts that impersonate Curve or use its brand. Please do not email these to the security address.
- Phishing, social engineering and ordinary MEV such as sandwich attacks.
- Theoretical issues, dust-level rounding, reverts that put no funds at risk, gas savings and best-practice advice.
- Test deployments and code that is not deployed.

## Submit a Report

Send one issue per email, with:

1. **Target**: chain, contract address and affected function.
2. **Cause**: the bug and the conditions it needs.
3. **Proof**: a runnable test against the deployed contracts on a fork at a recent block, with the command to run it. Mocks, redeployed contracts and impersonated admins do not count.
4. **Impact**: identify who could lose access to funds and estimate the amount at risk at the block you tested. Explain how you calculated it and whether the funds could be recovered.
5. **Address**: a wallet you can sign a message from to claim the reward.

## Rules

- Only the first complete report of a bug is eligible for a reward. Several reports with the same root cause count as one.
- Reports without a working proof are closed without review.
- Run the proof and check every claim yourself before you send it. Unverified AI or scanner output is closed without a reply, and repeat senders are blocked.
- Test on a local fork only, never on a live network or public testnet.
- Give Curve reasonable time to fix the bug before you tell anyone else.
- Exploiting a bug, or threatening to use or publish it, forfeits the reward.
- People who wrote or audited the affected code are not eligible.

## Deprecated Contracts

Bugs in these contracts earn no reward, even where they still hold funds. If funds are at risk, please report it anyway.

### Factories and Routers

| Contract | Chain | Address |
| --- | --- | --- |
| Metapool Factory | Ethereum | `0xB9fC157394Af804a3578134A6585C0dc9cc990d4` |
| CryptoSwap Factory | Ethereum | `0xF18056Bbd320E96A48e3Fbf8bC061322531aac99` |
| Curve Registry Exchange | Ethereum | `0x99a58482BD75cbab83b27EC03CA68fF489b5788f` |
| Llamalend v1 factory | Ethereum | `0xeA6876DDE9e3467564acBeE1Ed5bac88783205E0` |
| Llamalend v1 factory | Arbitrum | `0xcaEC110C784c9DF37240a8Ce096D352A75922DeA` |
| Llamalend v1 factory | Fraxtal | `0xf3c9bdAB17B7016fBE3B77D17b1602A7db93ac66` |
| Llamalend v1 factory | Optimism | `0x5EA8f3D674C70b020586933A0a5b250734798BeF` |
| Llamalend v1 factory | Sonic | `0x30D1859DaD5A52aE03B6e259d1b48c4b12933993` |

A pool or market created by one of these factories stays in scope unless a rule below excludes it.

### Pools and Markets

A pool or market is out of scope if, on the day you report, the Curve app hides it or warns that it is deprecated, retired, exploited or misconfigured. These files in the app's code hold the current lists:

- [Deprecated Llamalend and crvUSD mint markets](https://github.com/curvefi/curve-frontend/blob/main/apps/main/src/llamalend/markets.constants.ts), under `DEPRECATED_LLAMAS`
- [Hidden pools](https://github.com/curvefi/curve-frontend/blob/main/apps/main/src/dex/queries/pools-blacklist.query.ts)
- [Pools with warnings](https://github.com/curvefi/curve-frontend/blob/main/apps/main/src/dex/hooks/usePoolAlert.tsx) (other notices, such as the one on YieldBasis pools, do not affect scope)
- [Pools affected by the Vyper compiler bug](https://github.com/curvefi/curve-frontend/blob/main/apps/main/src/dex/features/pool-list/alerts.ts)

Llamalend v1 markets created after 12 November 2025 are also out of scope.
