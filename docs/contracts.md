# Contracts

Addresses for every network, with the job of each contract. Compare an address here with the [contracts API](https://memehub.trade/api/memehub/v1/contracts) before you sign anything.

## How a launch is built

A token is not one contract. The factory creates a set for each launch: the token, a market, a creator fee vault and a SAFU. The market trades on a bonding curve, then graduates into a Uniswap V4 pool where a hook collects the fee. Rewards pays out what is owed to X accounts, holders and NFT holders. The contracts listed below are the same for every token on a network.

The source code of every contract listed here is published on the network's block explorer and on Sourcify. The explorer shows the code that was deployed, so you can read it and compare it.

## What each contract does

| Contract | What it does |
|---|---|
| Factory | The entry point for launches. One transaction creates the token, its market, its creator fee vault and its SAFU, and can make the first buy. It also records the quote assets and routes a launch may use. |
| Rewards | Holds the funds owed to X accounts, daily token holders and NFT holders. Claims are proven against published Merkle roots that three of five independent attestors must sign. The attestors have no custody or execution key. |
| Uniswap V4 hook | Charges the launch fee on every swap in the token's Uniswap V4 pool, including swaps made through other routers. It cannot move liquidity and it cannot change the fee. |
| Market deployer | Creates a token's market. The market is a bonding curve that graduates into the canonical Uniswap V4 pool. Its liquidity belongs to the market contract and has no withdrawal function. |
| Fee vault deployer | Creates a token's fee vault, which holds the creator's fee policy. The policy is fixed when the token launches. |
| Trading vault deployer | Creates a trader's own vault. The owner keeps custody. Advanced orders run only with bounded, explicit on-chain authorization, never a login signature. |
| Token deployer | Creates the token, a standard ERC-20 that its holders can burn. |
| SAFU deployer | Creates a token's SAFU: a separately funded stablecoin cover. It is not price insurance, and no administrator can withdraw its funds. |
| CREATE2 deployer | A stateless helper that placed the hook at its required address. It holds no funds. |
| Per-token contracts | Each launch creates its own token, market, fee vault and SAFU. Their addresses come with each market in the [market API](api.md). |

## BNB Chain

Chain ID 56

| Contract | Address |
|---|---|
| Factory | `0x6701193c5ec9757831709f4efb3b07e76fb90d10` |
| Rewards | `0x84c1d98713d4216813a9bfad9390186a313f7bd2` |
| Uniswap V4 hook | `0xaaa86e7fd07d1f5bc8697a68597e1700023f6acc` |
| Market deployer | `0x0eb993ae9ca626bc29836552259bc55b565c3bf4` |
| Fee vault deployer | `0x859d3e1e0a7c652be935b554de32759ba4eea361` |
| Trading vault deployer | `0x86363cb08f4f1ea403da4cc6442beef7b62e5e6a` |
| Token deployer | `0x9d310f80b18e4982b57408e173254861edd8e778` |
| SAFU deployer | `0x7d0d52e7c47b9f22a007e9004fe990cabd8424a7` |
| Uniswap V4 pool manager | `0x28e2ea090877bf75740558f6bfb36a5ffee9e9df` (Uniswap's contract, not ours) |

## Robinhood Chain

Chain ID 4663

| Contract | Address |
|---|---|
| Factory | `0x8fbf9a4cbaa39a262e801f194907495a25883424` |
| Rewards | `0x9bc71e1067b220f39d32faf8e342c57d5e82b63c` |
| Uniswap V4 hook | `0xe8f581e9f18105032c181fef3a875b361893aacc` |
| Market deployer | `0x362caaa182a09d58bc90c4dca3e36a951c33a2c4` |
| Fee vault deployer | `0x6e1597b5ccd55071fdf42061b2829004cbdae975` |
| Trading vault deployer | `0x0c6441acfeca135e2ab280bd65ced8f523b43ab2` |
| Token deployer | `0x9d310f80b18e4982b57408e173254861edd8e778` |
| SAFU deployer | `0x7d0d52e7c47b9f22a007e9004fe990cabd8424a7` |
| Uniswap V4 pool manager | `0x8366a39cc670b4001a1121b8f6a443a643e40951` (Uniswap's contract, not ours) |

## Base

Chain ID 8453

| Contract | Address |
|---|---|
| Factory | `0x4f378bade855a753708dc43e53ba09603101d652` |
| Rewards | `0x0eb993ae9ca626bc29836552259bc55b565c3bf4` |
| Uniswap V4 hook | `0x928c45ef98e7f878028eac11dace21c3de046acc` |
| Market deployer | `0x859d3e1e0a7c652be935b554de32759ba4eea361` |
| Fee vault deployer | `0x86363cb08f4f1ea403da4cc6442beef7b62e5e6a` |
| Trading vault deployer | `0x6701193c5ec9757831709f4efb3b07e76fb90d10` |
| Token deployer | `0x9d310f80b18e4982b57408e173254861edd8e778` |
| SAFU deployer | `0x7d0d52e7c47b9f22a007e9004fe990cabd8424a7` |
| CREATE2 deployer | `0x23acfe0881a49bd96cfe555badc58d182f42f181` |
| Uniswap V4 pool manager | `0x498581ff718922c3f8e6a244956af099b2652b2b` (Uniswap's contract, not ours) |

## Solana

Raydium LaunchLab creates the token and runs its bonding curve. After graduation, trading moves to a Raydium CPMM pool.

| Program | Address |
|---|---|
| Raydium LaunchLab | `LanMV9sAd7wArD4vJFi2qDdfnVhFxYSUg6eADduJ3uj` |
| Raydium CPMM | `CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` |

See the [LaunchLab fee destinations](fees.md#solana--raydium-launchlab) and Raydium's [program reference](https://docs.raydium.io/reference/program-addresses).
