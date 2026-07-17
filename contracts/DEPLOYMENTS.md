# Deployed contracts (public registry)

> Source of truth in the private monorepo: `contracts/deployments/canonical.json`  
> This page lists **production-facing addresses** partners can verify on explorers.  
> It does **not** publish Solidity source of proprietary trading facets beyond what is already verified on-chain.

## Audit status (read first)

| Type | Status |
|------|--------|
| **Third-party firm audit** (Trail of Bits, OpenZeppelin, etc.) | **Not completed yet** |
| **Internal self-review** (vesting / token checklist) | Done — see [AUDIT-STATUS.md](AUDIT-STATUS.md) |
| **Explorer verification** (source uploaded where noted) | Partial — token / vesting marked verified on Etherscan |

Filenames like `arbitrum-one-audited-*.json` in the private repo mean **internal deploy snapshots**, **not** a completed external audit report.

---

## Governance

| Role | Address | Notes |
|------|---------|--------|
| Gnosis Safe (3/5) | [`0x057aB15119212D1308aF26F6491956c82E89b6d5`](https://app.safe.global/home?safe=eth:0x057aB15119212D1308aF26F6491956c82E89b6d5) | Treasury / contract owner where wired |

---

## Ethereum mainnet (chainId `1`) — token layer

| Contract | Address | Explorer |
|----------|---------|----------|
| **99X Token** (`X99`) | `0xa49D305A0f2eb615Fc771CCAba45f9A2D0348442` | [Etherscan](https://etherscan.io/address/0xa49D305A0f2eb615Fc771CCAba45f9A2D0348442#code) · verified |
| **99X Vesting Vault** | `0x2Ff872e7E3157B2CFDcAbCd9bbb75aF26ABDAa8a` | [Etherscan](https://etherscan.io/address/0x2Ff872e7E3157B2CFDcAbCd9bbb75aF26ABDAa8a#code) · verified |
| DepositVault (ETH) | `0xB55020Ba78a80A35dD93F953E265898319e264DF` | [Etherscan](https://etherscan.io/address/0xB55020Ba78a80A35dD93F953E265898319e264DF) |

Max supply (token): **1,000,000,000** 99X · owner = Safe above.

---

## Arbitrum One (chainId `42161`) — trading / DeFi layer

| Contract | Address | Explorer |
|----------|---------|----------|
| **PerpDEX Vault v2** (user deposits) | `0x7C00724033Dfb62A581DB362c124EAcCc565f76B` | [Arbiscan](https://arbiscan.io/address/0x7C00724033Dfb62A581DB362c124EAcCc565f76B) |
| PerpDEX Vault (legacy registry entry) | `0x43b606003eB94aa998382B1490D0aF8E83380308` | [Arbiscan](https://arbiscan.io/address/0x43b606003eB94aa998382B1490D0aF8E83380308) |
| **USDB** (canonical) | `0xE9c4F6dC4E86df7825A58a941EdCA4A3d011CD66` | [Arbiscan](https://arbiscan.io/address/0xE9c4F6dC4E86df7825A58a941EdCA4A3d011CD66) |
| **USDBVaultV2** | `0xDf2A388501E428F0208d039B448bDD237c308b6D` | [Arbiscan](https://arbiscan.io/address/0xDf2A388501E428F0208d039B448bDD237c308b6D) |
| **InsuranceFund** | `0x4bf7A0B3b5aE03114079985fafbb3993951415B9` | [Arbiscan](https://arbiscan.io/address/0x4bf7A0B3b5aE03114079985fafbb3993951415B9) |
| FeeDistributor | `0x400D24ff63Ed9eFa4A323fC9810b1367E0BAA8f4` | [Arbiscan](https://arbiscan.io/address/0x400D24ff63Ed9eFa4A323fC9810b1367E0BAA8f4) |
| TimelockGovernance | `0xbA2E85Cc4b605D9B58dFc749B5F0078F765b759E` | [Arbiscan](https://arbiscan.io/address/0xbA2E85Cc4b605D9B58dFc749B5F0078F765b759E) |
| PerpDEX Diamond (proxy) | `0x9206BfDEe90ce9B1af28CEdDBb088B828bFa2C46` | [Arbiscan](https://arbiscan.io/address/0x9206BfDEe90ce9B1af28CEdDBb088B828bFa2C46) |
| USDC (native Arb) | `0xaf88d065e77c8cC2239327C5EDb3A432268e5831` | Circle USDC |

### External oracles (Chainlink — not 99X-owned)

| Feed | Address |
|------|---------|
| BTC/USD | [`0x6ce185860a4963106506C203335A2910413708e9`](https://arbiscan.io/address/0x6ce185860a4963106506C203335A2910413708e9) |
| ETH/USD | [`0x639Fe6ab55C921f74e7fac1ee960C0B6293ba612`](https://arbiscan.io/address/0x639Fe6ab55C921f74e7fac1ee960C0B6293ba612) |

---

## Multi-chain DepositVault (CREATE2)

Same bytecode / address pattern on several L2s (where deployed):

| Chain | Address |
|-------|---------|
| Base / OP / Polygon / BSC / Avalanche (CREATE2) | `0xC1CD28a812113Fd49A52D74F3A4b557633Dd01fD` |
| Ethereum (separate deploy) | `0xB55020Ba78a80A35dD93F953E265898319e264DF` |

Verify per-chain on the corresponding explorer before sending funds.

---

## Intentionally omitted from this public pack

- Operator EOAs / hot-wallet ceremony details  
- Deprecated mocks (`USDB_PILOT`, `X963Mock`, testnet-only catalogs)  
- Full Diamond facet ABI dump / proprietary matching bytecode commentary  
- Pending Safe transaction queues / internal nonce ops  

Full diligence under NDA: private monorepo + optional auditor access.
