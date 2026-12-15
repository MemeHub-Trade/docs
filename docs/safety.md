# Safety and verification

Verification and SAFU answer different questions. Neither guarantees a token's price.

| | Topic | Summary |
|---|---|---|
| 01 | [Identity](#creator-identity) | Optional Didit verification ties a creator to a specific wallet. |
| 02 | [Protection](#safu-reserve) | An optional funded SAFU reserve, locked for at least 30 days, with visible limits. |
| 03 | [Keys](#wallet-permissions) | Memehub never asks for a primary wallet private key. |

## Creator identity

A verified creator. A specific wallet.

Complete identity verification with Didit. Your result applies to the wallet you choose and the projects it creates.

Memehub stores the verification result, expiry and provider reference. Identity documents, selfies, names and other identity details stay with Didit.

Connect a wallet and sign an ownership proof in My Space before starting verification.

Verification is platform-sponsored, subject to availability. A KYC badge verifies creator identity; it is not a token audit or a guarantee of safety. Approved live wallets receive a 10% ranking adjustment within eligible trends.

## SAFU reserve

SAFU has limits. They are visible.

On eligible EVM networks, a creator can fund an allowlisted stablecoin reserve at launch and lock it for at least 30 days. Top-ups and extensions cannot shorten the lock.

| Rule | Value |
|---|---|
| Minimum lock | At least 30 days. Top-ups and extensions cannot shorten it. |
| Decision | 3 of 5, decided by multisig. |
| Appeal window | 72 hours before any decision. |
| Payout | Pro rata: 1% of supply gives 1% of the reserve. |

**Covered**

- Approved creator abuse
- Approved claims, based on finalized pre-incident ownership

**Not covered**

- Normal market losses
- A project without a funded reserve has no SAFU coverage
- Excluded shares are not redistributed

### How a claim is decided

1. **Case opened.** A finalized pre-incident ownership snapshot is recorded.
2. **72-hour appeal window.** No decision can be made before it closes.
3. **Multisig decision.** A 3-of-5 multisig approves or rejects the case.
4. **Pro-rata claims.** If approved, holders claim by their pre-incident ownership.

Funding, lock, disputes and claimability are read from the deployed reserve. See the SAFU deployer addresses on the [contracts page](contracts.md).

## Wallet permissions

Your keys stay yours.

- **No private keys.** Memehub never asks for a primary wallet private key.
- **Ownership proof only.** Linking a wallet only proves ownership.
- **Bounded automation.** Automated orders require separate, bounded vault permissions with token, amount, slippage, expiry and gas limits.

Neither verification nor SAFU guarantees a token's price.
