# Guide

A practical guide to wallets, token launches, trading and revenue on Memehub. For integrations, see the [API reference](api.md).

- [Get started](#get-started)
- [Launch walkthrough](#launch-walkthrough)
- [Networks](#networks-and-pairs)
- [Fees and revenue](#fees-and-creator-revenue)
- [Calculators](#calculators)
- [NFT membership](#nft-membership)
- [Market data](#how-market-updates-work)
- [Permissions](#wallet-and-platform-permissions)
- [FAQ](#faq)

## Get started

- **Find a market.** Open Discover or Trade, choose a network and search by token name, ticker or address. Network and token address identify a market together.
- **Connect the right wallet.** Choose Solana for a Solana wallet, or Ethereum for Base, BNB Chain and Robinhood. Connecting a wallet does not approve a trade.
- **Review before signing.** Select buy or sell, enter the amount and review the current quote, fee and minimum output. Wallet confirmation submits the transaction; the transaction's result determines execution.
- **Create a token.** In Launch, choose a supported pair, add the name, symbol, artwork and optional social links, then review the revenue settings. After the launch is confirmed, Memehub opens the token page. You can copy its link from that page.

> A confirmed token may briefly show "Waiting for market data" while its market data updates. Use the existing transaction status instead of creating the same token again.

## Launch walkthrough

### 1. Choose the network and pair

Launch opens on Solana. Select another network if needed, then choose an enabled pair asset. The pair is the currency buyers pay and sellers receive. On Robinhood, a stock pair uses that stock token and its own decimals, not ETH units. Keep native gas currency in your wallet even when trading a stock pair.

### 2. Give the token its identity

Add a name, ticker, description and artwork. Images are uploaded through the form; Website, X, Discord and Telegram are optional HTTPS links (an X or Telegram @handle is turned into its link) and are written into the token's metadata file. Solana names allow 32 UTF-8 bytes and symbols 10; the EVM flow allows 64 and 16 respectively. Review the uploaded image and links before signing because the launch records its metadata reference.

### 3. Review the fee and creator revenue

New Solana launches use a fixed 2.25% trading fee. On the curve, the token creator earns 1%, Memehub keeps 1% and Raydium receives 0.25%. On EVM networks, choose a total fee between 0% and 10% and split the creator allocation among the destinations available on that network.

### 4. Enter the initial buy

The creator provides a positive initial buy in the selected pair currency. Its minimum output and signing steps are shown before submission. Keep additional funds for gas, account creation and any optional reserve. The token creation and initial buy execute atomically. If either step fails, the complete transaction reverts.

### 5. Review optional protection

Where enabled, SAFU accepts only approved stablecoins and locks the creator-funded reserve for at least 30 days. Its decision and claim process applies to approved creator abuse. It does not cover ordinary price declines. KYC verifies a wallet owner through the configured provider; it does not certify the token contract or promise returns.

### 6. Sign, confirm and share

First verify wallet ownership if prompted, then inspect the transaction in the correct wallet kit. Some token pairs need a separate allowance approval. A submitted transaction remains attached to the launch until its outcome is verified. If confirmation is delayed, check the existing transaction rather than creating another token. Once confirmed, the token page provides its contract address, transaction link and share link.

### How the bonding curve graduates

A launch creates one billion tokens: 793.1 million are allocated to curve inventory and 206.9 million to initial liquidity. Curve purchases increase the reserve and advance progress toward the target; curve sales move it back. The target measures net quote reserves, not market capitalization or gross trading volume. The final purchase can use less than the requested input when only a small amount remains.

On Solana, Raydium LaunchLab targets 85 SOL in net curve reserves. Raydium moves completed curves to CPMM and burns the LP shares at graduation. EVM markets move to their Uniswap V4 pools.

### If something goes wrong

- **Wallet rejected:** no new transaction is assumed to have landed. If a transaction hash exists, check it first.
- **Waiting for market data:** keep the confirmed token link. The page updates when its recorded data becomes available.
- **Initial buy incomplete:** the recovery flow must use the existing token and submitted buy transaction; do not launch a duplicate.
- **Network or provider unavailable:** display reads may retain the last committed data. A transaction still needs current validation.

## Networks and pairs

| Network | Pair assets |
|---|---|
| Solana | SOL. A Raydium LaunchLab curve targets 85 SOL before moving to CPMM. |
| Robinhood | ETH and the stock assets enabled in the deployment allowlist. The Launch selector uses each approved asset's decimals. |
| Base | ETH and any additional assets explicitly enabled by that deployment. |
| BNB Chain | BNB and any additional assets explicitly enabled by that deployment. |

Availability is network-specific. The [live configuration](https://memehub.trade/api/memehub/v1/config) lists the current pair assets, supported revenue routes and capability flags. An unavailable feature stays disabled; a network name alone does not mean every feature is active.

## Fees and creator revenue

### Solana LaunchLab

New Memehub launches use a fixed 2.25% total trading fee. The token creator earns 1% on the curve, claimable directly through Raydium. Memehub keeps 1% and Raydium receives 0.25%. Historical supplemental earnings from the previous fee split remain payable through Memehub batches.

After graduation, the total trading fee stays at 2.25% in Raydium CPMM. For the rates and recipients by phase, see the [LaunchLab fee table](fees.md#solana--raydium-launchlab).

### EVM fees and revenue routes

On EVM networks, the launch fee selector accepts 0%–10%. The settings are recorded with the token. Here is how that fee is allocated.

| Share of the collected fee | Goes to |
|---|---|
| 50% | Creator allocation |
| 12.5% | NFT revenue reserve |
| 37.5% | Platform treasury |

This is a 50% creator / 50% platform split. The NFT reserve receives 25% of the platform half, not an additional 25% of the trade amount.

For example, a total collected fee of 1 unit allocates 0.5 to the creator, 0.125 to the NFT reserve and 0.375 to the treasury. Network transaction costs are separate.

### Choose where the creator allocation goes

A launch can use up to five weighted revenue routes, totaling 100% of the creator allocation. The available choices can include a wallet, an X account, buyback and burn, holders or liquidity. Only routes enabled for the selected network can be submitted. The interface does not activate a route simply because it is described here.

| Destination | What it means |
|---|---|
| Wallet | Credit the selected recipient. The connected wallet is the initial default. |
| X account | Assign revenue to the numeric X identity. The account owner must authenticate and verify a payout wallet to claim. |
| Buy & burn | Reserve funds for authorized purchases followed by a real token burn. Budget availability, transaction limits and execution permissions still apply. |
| Token holders | Reserve revenue for the accepted holder snapshot and claim process. A badge alone does not mean claims are open. |
| Add liquidity | Reserve the allocation for liquidity execution under the market's rules. |

For example, 15% burn, 25% liquidity, 40% wallet and 20% holders split only the creator half. With 1 unit of total fees, those routes receive 0.075, 0.125, 0.2 and 0.1 units respectively, before integer rounding. They do not change the platform half.

For markets using the Uniswap V4 release, the immutable Memehub fee applies through the pool hook. Any protocol fee enabled by Uniswap governance is separate and is included in the executable quote; it is not part of the Memehub revenue split.

See [fee destinations](fees.md) for the treasury, and the [contracts page](contracts.md) for every contract address and what it does.

## Calculators

The website has two small calculators. They do arithmetic on the rules above; they do not read any token's live state and do not predict prices, volume or returns. The formulas are below; the interactive versions are on [memehub.trade/docs](https://memehub.trade/docs#calculators).

### Bonding-curve simulator

Progress is the net pair-asset reserve divided by the graduation target. On Solana the target is 85 SOL, read live from the network configuration.

### EVM creator revenue calculator

For the Solana creator rate, see the [LaunchLab fee breakdown](fees.md#solana--raydium-launchlab).

```text
total fee per day   = daily volume × total fee %
creator per day     = total fee per day × 50%
NFT reserve per day = total fee per day × 12.5%
treasury per day    = total fee per day × 37.5%
```

Example: $10,000 daily volume at a 2% fee collects $200 per day. The creator share is $100 per day, $3,000 per 30 days and $36,500 per 365 days; the NFT reserve gets $25 and the treasury $75 per day.

This estimate assumes constant daily volume. On eligible EVM markets, the creator share is divided among the selected destinations.

## NFT membership

The collection is configured for 2,222 NFTs: 2,000 Base, 200 Premium and 22 VIP. Revenue weights are 1×, 7× and 50× respectively. Eligible EVM markets fund the NFT revenue reserve.

Current availability comes from [`GET /api/memehub/v1/config`](https://memehub.trade/api/memehub/v1/config). A capability flag does not replace the contract's sale window or eligibility checks. The [Genesis sale page](https://memehub.trade/membership) shows the current price and remaining supply.

Whitelist referral links count completed, eligible applications attributed to the link. Visits alone do not count. Existing applications are preserved and cannot be retroactively credited to another referrer; self-referrals and duplicate applications do not add credit. A referral count represents qualified accounts, not a guarantee of distinct human identities.

## How market updates work

Market tables, candles, trades and holders come from recorded on-chain activity. Live checkpoint events tell the interface when to read a new snapshot. They are update signals, not trade execution messages.

If updates are delayed, the last committed snapshot can remain visible with a delayed-data status. Missing prices remain unknown. Quotes and transaction preparation still require their separate live checks.

Charts are denominated in the market's pair asset unless the response explicitly states otherwise. A SOL or ETH price is not a USD price.

## Wallet and platform permissions

Wallet linking uses a signed ownership challenge. Transaction preparation returns a transaction for your wallet to review and sign. Memehub does not ask you to paste your wallet's private key.

Advanced orders, X rewards, SAFU, voice rooms and verification depend on their own deployment and provider acceptance. Check the current interface and capability flags before relying on them. See [Safety and verification](safety.md) for identity and reserve details.

The [API reference](api.md) is public.

## FAQ

### What does it cost to create a token?

A Solana launch includes a network fee, rent for the mint, market and token accounts, and Metaplex metadata creation. The launch form shows the current itemized SOL estimate.

The creator's initial buy is separate: at least 0.01 SOL on Solana, shown with each network's minimum in the launch form. Rent is a deposit for storing accounts and the exact amounts can change, so keep a margin and read the figures in the launch form before signing.

### How does the bonding curve work, and when does a token graduate?

Every token starts with one billion units. Buyers and sellers trade against the curve, so the price moves with the amount already bought. Progress is the net pair-asset reserve divided by the graduation target. On Solana, LaunchLab targets 85 SOL and graduates to Raydium CPMM. EVM networks use the venue shown on the token page.

### How do creator fees work?

Creators of new Solana tokens earn 1% on the bonding curve. See the [LaunchLab fee breakdown](fees.md#solana--raydium-launchlab). On EVM networks, half the collected Memehub fee funds the selected creator destinations.

### What happens after the target is reached?

Of the one billion tokens, 79.31% is curve inventory and 20.69% is reserved as initial liquidity. When the target is reached, Raydium moves Solana liquidity to CPMM and burns the LP shares. Each venue applies its own fee rules after graduation.

### How are EVM platform fees allocated?

The platform half is split into a 12.5% NFT revenue reserve and a 37.5% platform treasury, both measured as a share of the total collected fee. See [Fees and revenue](#fees-and-creator-revenue) for the breakdown.

### Are KYC and SAFU required?

No, both are optional. KYC verifies the wallet owner through the configured provider and does not certify the token or promise returns. Eligible EVM launches can optionally fund SAFU. Check the [live configuration](https://memehub.trade/api/memehub/v1/config) for what each network supports now.
