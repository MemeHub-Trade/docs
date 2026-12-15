# Memehub documentation

Memehub is a launchpad and market for community tokens on Solana, Base, BNB Chain and Robinhood Chain.

- Website: [memehub.trade](https://memehub.trade)
- Live docs: [memehub.trade/docs](https://memehub.trade/docs)

This repository holds the public documentation in Markdown. It contains no application source code.

## Contents

| Page | What it covers |
|---|---|
| [Guide](docs/guide.md) | Wallets, launching a token, networks, fees and revenue, NFT membership, market data, permissions and FAQ |
| [Fee destinations](docs/fees.md) | Solana LaunchLab fee table, EVM fee allocation and fee-related addresses |
| [Contracts](docs/contracts.md) | Every contract address per network and what each contract does |
| [API reference](docs/api.md) | Public market data endpoints, live events, wallet actions and bots |
| [Integrations](docs/integrations.md) | What integration teams need and an acceptance checklist |
| [Safety and verification](docs/safety.md) | Creator identity verification, the SAFU reserve and wallet permissions |

## Live sources

Some values on the website are read live. Treat these as the source of truth over any copy here:

- Network configuration: [`/api/memehub/v1/config`](https://memehub.trade/api/memehub/v1/config)
- Contract addresses: [`/api/memehub/v1/contracts`](https://memehub.trade/api/memehub/v1/contracts)
- OpenAPI 3.1 specification: [`/api/memehub/v1/openapi`](https://memehub.trade/api/memehub/v1/openapi)

Always compare an address with the live contracts API before you sign anything.
