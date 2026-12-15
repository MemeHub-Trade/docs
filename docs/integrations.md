# Integration readiness

Market data, launch and trade preparation need different integrations. Reading Memehub's public API does not automatically list its tokens or add swap routing on another platform.

[OpenAPI JSON](https://memehub.trade/api/memehub/v1/openapi)

## Available integration materials

- Public [API reference](api.md) and [OpenAPI 3.1 JSON](https://memehub.trade/api/memehub/v1/openapi) for market discovery, snapshots, history, quotes and wallet preparation.
- [Live network configuration](https://memehub.trade/api/memehub/v1/config) for supported pairs, capability flags and the LaunchLab fee policy.
- Persistent SSE events at `/api/memehub/v1/events` to invalidate market snapshots without interval polling.
- [Launch walkthrough](guide.md#launch-walkthrough), [fee allocation](guide.md#fees-and-creator-revenue), graduation behavior and administration permissions.

## Partner-specific acceptance

| Platform | Required follow-up |
|---|---|
| GMGN | Confirm token discovery and trade routing for Memehub's Raydium LaunchLab and CPMM markets. [Official integration surface](https://github.com/GMGNAI/gmgn-skills/blob/main/docs/cli-usage.md) |
| Axiom | Arrange protocol and market support with its integration team. Its public product describes supported networks; no automatic third-party launchpad acceptance is established here. [Official platform overview](https://axiom.trade/adhd) |
| Proxima | Provide network-specific launch instructions, currency rules, creator fee routes and confirmation handling. Proxima selects launchpads explicitly. [Supported launchpads](https://docs.proxima.tools/overview/supported-launchpads-and-blockchains/) |
| Trading bots | Use the correct ABI/IDL and deployed program version, simulate the transaction, enforce amount and expiry limits, then sign in the bot owner's wallet. The browser session API is not an unrestricted server execution key. |

These are integration requirements and preparation materials. No partner acceptance, listing or routing agreement is claimed.

## Acceptance checklist

- Pin the chain ID or genesis hash, factory/program identity, deployment version and verified source artifact.
- Decode token creation and trade events, including raw integer amounts and asset decimals. Preserve unknown USD values.
- Validate curve quotes, fee destinations, slippage, deadlines and transaction failure handling.
- EVM markets graduate to Uniswap V4. Solana markets trade on Raydium LaunchLab before graduation and on Raydium CPMM afterward. Read the graduated pool's live trade and creator fees.
- Test reconnects, reorganizations, delayed market data and duplicate delivery without duplicate orders.
- Agree on server-to-server authentication, rate limits and support ownership with the receiving platform. Do not bypass same-origin browser authentication or repurpose private provider credentials.

## What the public API does not provide

It does not guarantee third-party listing, grant permission to use a partner's private APIs, provide a funded signing wallet or enable a capability that is closed in the live configuration. Partner applications and commercial agreements remain separate from this technical package.
