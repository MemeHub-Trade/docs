# Fee destinations

What buyers and sellers pay on Solana, and how fees are allocated on eligible EVM markets.

## Solana · Raydium LaunchLab

New Memehub launches use a fixed 2.25% trading fee. On the curve, the token creator earns 1%, Memehub keeps 1%, and Raydium receives 0.25%.

| Total trading fee | Token creator on the curve | Memehub net on the curve | Raydium on the curve | CPMM swap fee | CPMM pool-creator fee |
|---|---|---|---|---|---|
| 2.25% | 1% | 1% | 0.25% | 0.2% | 2.05% |

The website reads this table live from the [network configuration](https://memehub.trade/api/memehub/v1/config).

The full 1% creator fee accrues directly in Raydium and is claimable by the token creator. Historical supplemental earnings from the previous fee split remain payable through Memehub's signed batches.

The total trading fee stays at 2.25% after graduation to Raydium CPMM. The CPMM pool-creator fee is charged in SOL on buys and sells. Memehub receives that fee after Raydium's protocol share. The token creator's separate curve payout applies while trading is on the bonding curve. LP shares are burned at graduation.

Connect the recipient wallet on the token's Trade page to claim available fees. The token creator can claim accrued curve fees after graduation. Memehub's platform wallet can claim the pool fees once the market has graduated. Claims pay out as wrapped SOL.

See [Raydium creator fee claims](https://docs.raydium.io/products/launchlab/creator-fees).

## EVM fee allocation

| Share of the collected fee | Goes to |
|---|---|
| 50% | Creator destinations |
| 12.5% | NFT revenue reserve |
| 37.5% | Platform treasury |

The creator allocation follows the token's selected wallet, X, burn, holder or liquidity routes. It does not automatically belong to the platform treasury. NFT revenue remains reserved while sales are closed; it is not an additional trading fee.

Fees accrue through the market and its fee accounts. The treasury address is the beneficiary of its allocation, not an address to send a trade payment to directly. A token's Trade page shows that token's fee and creator destinations.

## Uniswap V4 deployment update · November 15, 2026

The V4 factories and rewards contracts below have been deployed and checked against their deployment receipts. Check the [live network configuration](https://memehub.trade/api/memehub/v1/config) for the available features and current graduation venue.

The EVM platform starts from these new contracts. Earlier EVM deployments and their token histories are outside the current application.

### Robinhood

V4 factory deployment: block 115297396. Only this factory is used for new launches.

| Role | Address |
|---|---|
| Treasury | `0x732E8A996F0EC208AB7E19ac7dF73867f1F56B60` |
| Recorded factory owner | `0x732E8A996F0EC208AB7E19ac7dF73867f1F56B60` |
| Uniswap V4 factory | `0x8fbf9a4cbaa39a262e801f194907495a25883424` |
| Uniswap V4 rewards | `0x9bc71e1067b220f39d32faf8e342c57d5e82b63c` |

### BNB Chain

V4 factory deployment: block 133817171. Only this factory is used for new launches.

| Role | Address |
|---|---|
| Treasury | `0x732E8A996F0EC208AB7E19ac7dF73867f1F56B60` |
| Recorded factory owner | `0x732E8A996F0EC208AB7E19ac7dF73867f1F56B60` |
| Uniswap V4 factory | `0x6701193c5ec9757831709f4efb3b07e76fb90d10` |
| Uniswap V4 rewards | `0x84c1d98713d4216813a9bfad9390186a313f7bd2` |

### Base

V4 factory deployment: block 57959191. Only this factory is used for new launches.

| Role | Address |
|---|---|
| Treasury | `0x732E8A996F0EC208AB7E19ac7dF73867f1F56B60` |
| Recorded factory owner | `0x732E8A996F0EC208AB7E19ac7dF73867f1F56B60` |
| Uniswap V4 factory | `0x4f378bade855a753708dc43e53ba09603101d652` |
| Uniswap V4 rewards | `0x0eb993ae9ca626bc29836552259bc55b565c3bf4` |

## Trading venues

EVM markets created through the current factories graduate to the canonical Uniswap V4 pool manager. Earlier EVM markets are not included in this release.

Read the [fee and route guide](guide.md#fees-and-creator-revenue) or inspect the [market API](api.md) for token-specific information.
