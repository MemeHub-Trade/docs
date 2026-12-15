# API reference

Use the same-origin `/api/memehub/v1` endpoints to read the data used by Memehub. Public market reads do not require a wallet session. Authentication and transaction preparation are separate flows.

[OpenAPI 3.1 specification](https://memehub.trade/api/memehub/v1/openapi) · [Integration readiness](integrations.md)

- [Quick start](#quick-start)
- [Market endpoints](#public-get-endpoints)
- [Live events](#live-checkpoint-events)
- [Response handling](#read-responses-honestly)
- [Wallet actions](#authentication-and-wallet-actions)
- [Contracts and bots](#contracts-and-bots)

## Quick start

Start with configuration, then fetch markets on a specific network. These examples only read public data.

```bash
curl 'https://memehub.trade/api/memehub/v1/config'
curl 'https://memehub.trade/api/memehub/v1/markets?chain=base&sort=volume'
```

For a token request, replace `{chain}` and `{address}` with the exact network and address returned by the markets endpoint. Solana addresses are case-sensitive.

## Public GET endpoints

| Endpoint | Description |
|---|---|
| `GET /api/memehub/v1/config` | Network capability flags, enabled pair assets, fee allocation and NFT configuration. Read this before offering network-specific actions. |
| `GET /api/memehub/v1/markets` | Available markets. Parameters: `chain` (`base`, `bnb`, `robinhood`, `solana` or `all`), `q` (name, ticker or address, up to 80 characters), `sort` (`new`, `volume`, `marketcap` or `trending`), `phase` (`all`, `new`, `curve` or `graduated`), `kyc` (`verified` or `none`, by creator identity verification) and `cursor`. Each market also carries `creatorKyc` and, when its owner chose to show it, `creatorX`. |
| `GET /api/memehub/v1/markets/{chain}/{address}` | One market, identified by its network and token address. |
| `GET /api/memehub/v1/markets/{chain}/{address}/live` | One snapshot for market details, trades, holders and candles. Parameters: `interval`, `tradesLimit`, `holdersLimit` and `candlesLimit`. |
| `GET /api/memehub/v1/markets/{chain}/{address}/trades` | Recent trades. Parameter: `limit`. |
| `GET /api/memehub/v1/markets/{chain}/{address}/holders` | Recorded holder balances. Parameter: `limit`. |
| `GET /api/memehub/v1/markets/{chain}/{address}/candles` | OHLC candles. Parameters: `interval` and `limit`. Read `currency` and `denomination` before labeling the chart. |
| `GET /api/memehub/v1/contracts` | Deployment references, including EVM factories, rewards contracts, Uniswap V4 addresses and quote assets. |
| `GET /api/memehub/v1/contracts/abi/{name}` | JSON ABI of the factory, market or hook contract on the EVM networks. |
| `GET /api/memehub/v1/markets/solana/{address}/pool` | Raydium CPMM pool address and live fee rates after graduation. |

### Intervals and limits

Supported candle intervals are `1m`, `5m`, `15m`, `1h`, `4h` and `1d`. Supply the interval explicitly so separate endpoints use the same window. Candle requests accept up to 500 rows; trade and holder requests accept up to 200 rows.

### Pagination and multiple networks

Use the returned `nextCursor` for a single network. An all-chain response can include `nextCursors` keyed by network; continue each network separately. Do not treat one network's cursor as a shared all-chain cursor. A missing USD metric is unknown and may sort after priced markets.

Data availability can differ by network. Check the returned availability and data-status fields; do not fill missing networks with synthetic rows.

## Live checkpoint events

```text
GET /api/memehub/v1/events?chains=base,solana
```

This is a same-origin Server-Sent Events stream. `chains` is a comma-separated selection of `base`, `bnb`, `robinhood` and `solana`. Only configured networks are subscribed.

```js
const source = new EventSource("/api/memehub/v1/events?chains=base");
for (const event of ["snapshot", "checkpoint", "reset"]) {
  source.addEventListener(event, ({ data }) => {
    const { chain, revision } = JSON.parse(data);
    // Coalesce in-flight reads, then reload the affected market snapshot.
    refreshMarket(chain, revision);
  });
}
// Close when the view is disposed.
source.close();
```

Each event carries only `{"chain":"base","revision":"…"}`. A revision is an opaque invalidation token, not a price, balance or transaction receipt. Re-read on reconnect or reset, including when the revision has not advanced. Never use event arrival as authorization to submit a trade.

The browser reconnects automatically. Handle stream errors, avoid concurrent duplicate snapshot reads and close unused connections. Comment heartbeats keep the connection alive without providing market data.

## Read responses honestly

- **Committed data:** market reads may return a previous committed snapshot while new updates are being processed. Inspect `dataStatus`, or per-network `dataStatuses` on market lists, including the `state`, `timestamp` and `reason` fields.
- **Unknown is not zero:** preserve null prices, market caps, liquidity and other unavailable measurements. Older recorded price observations can have their own `priceStatus.asOf`.
- **Units matter:** raw token quantities may be integer strings. Apply the asset's decimals; read `currency` and `denomination` for chart values. Timestamps in market data use Unix seconds unless the field explicitly contains an ISO date.
- **Errors:** check HTTP status before reading data. API errors generally contain `error` and may include `code`. A 503 is unavailable data or a disabled capability, not an empty successful result. Back off on failed requests.

These read endpoints are for display. The quote and preparation paths retain independent live validation; a displayed snapshot does not guarantee that a trade can currently execute.

## Authentication and wallet actions

Wallet-bound actions use an ownership challenge from `POST /api/memehub/v1/auth/challenge`, followed by a wallet signature submitted to `POST /api/memehub/v1/auth/verify`. Session cookies and same-origin checks apply. Use the site's wallet flow; never submit a seed phrase or private key.

`POST /api/memehub/v1/launch/prepare` and `POST /api/memehub/v1/markets/{chain}/{address}/trade/prepare` prepare transactions for the wallet. Preparation is not execution. The wallet must sign and submit, and the resulting transaction must be confirmed. `POST /api/memehub/v1/launch/confirm` verifies a submitted launch before the interface opens its token page.

Check the selected network's capability flags and current quote before preparing an action. Disabled NFT, rewards, orders or other features cannot be enabled by choosing a different API route.

See the [product guide](guide.md#fees-and-creator-revenue) for fee allocation and network behavior.

## Contracts and bots

A bot can call the contracts directly with its own key, or use the API only for reads. Start with the addresses; nothing in this section needs a wallet session.

```bash
curl 'https://memehub.trade/api/memehub/v1/contracts'
curl 'https://memehub.trade/api/memehub/v1/contracts/abi/market'
```

Use `/contracts` and the verified ABI to pin EVM chain IDs and addresses. Use `/config` to check which networks, quote assets and launch fee policies are currently available. Solana program addresses are listed in the [Raydium program reference](https://docs.raydium.io/reference/program-addresses). See also the [contracts page](contracts.md).

### BNB Chain and Robinhood Chain

Every token has its own market contract, and that market is the router. There is no separate router to approve. Its address is `marketAddress` in the market responses. The same functions work on the curve and after graduation; once graduated, the market swaps through its Uniswap V4 pool.

```solidity
buy(uint256 amount, uint256 minOut, address recipient, uint256 deadline) payable
sell(uint256 amount, uint256 minOut, address recipient, uint256 deadline)
quoteBuy(uint256 gross) view returns (spent, output, fee, net)
quoteSell(uint256 amount) view returns (output, fee, gross)
```

- **Buy:** `amount` is the quote amount in its smallest unit. If the market's quote asset is the native coin, send exactly `amount` as the transaction value. If it is an ERC-20, approve the market for `amount` first and send no value. Input the curve does not use is refunded.
- **Sell:** approve the token to the market for `amount`, then call `sell`. The quote asset goes to `recipient`.
- **Slippage:** read `quoteBuy` or `quoteSell` in the same block as your transaction and set `minOut` from its output. The call reverts when the output would be lower, and when `deadline` (a Unix timestamp in seconds) has passed.
- **Events:** `Trade(sender, beneficiary, buy, quoteAmount, tokenAmount, feeAmount, poolPhase)` on each buy and sell, and `Graduated` and `V4Graduated` when the curve completes. A swap made directly on the Uniswap V4 pool after graduation also pays the market fee through the hook.
- **Launching a token:** `launchAndBuy` on the factory takes revenue routes and proofs. Build it with `POST /api/memehub/v1/launch/prepare` instead of encoding it by hand.

### Solana

Use [Raydium LaunchLab instructions](https://docs.raydium.io/products/launchlab/instructions) while the token is on its bonding curve. After graduation, use [Raydium CPMM swaps](https://docs.raydium.io/products/cpmm/instructions) for the market's `raydiumPool`. Read the pool endpoint for live trade and creator fee rates.

### Or let the API build the transaction

Use `POST /api/memehub/v1/quote` for a quote and `POST /api/memehub/v1/markets/{chain}/{address}/trade/prepare` for a transaction your own key signs and sends. They need a wallet session: sign the ownership challenge with the bot's key through `auth/challenge` and `auth/verify` and keep the session cookie. There are no partner API keys, and the server never holds a key or spends funds.

Check `capabilities.trading` for the network in `/config` before you trade, back off on 429 and 503 responses, and treat any displayed price as informational: the contract call or prepared transaction is what decides the fill.
