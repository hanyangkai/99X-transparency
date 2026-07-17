# 99X — Public Transparency

> **Purpose:** Prove that 99X is a real, production-grade perpetual exchange — without publishing proprietary core systems.

| | |
|---|---|
| **Product** | [99x.exchange](https://99x.exchange) |
| **iOS** | `com.99x.app` (App Store / TestFlight) |
| **Lab** | 963x Labs |
| **This repo** | Architecture principles, product scope, security posture — **documentation only** |

---

## What this repo is

A **partner-facing transparency pack**:

- High-level system design (event-driven, ledger, risk-before-match)
- Product surface (Perps, Spot, Prediction, DeFi, mobile)
- Security & compliance principles
- What remains private (and why)

## What this repo is not

- Not the production monorepo  
- Not matching-engine source  
- Not deployment runbooks, secrets, or infra configs  
- Not admin / internal APIs  

See **[PUBLIC-VS-PRIVATE.md](PUBLIC-VS-PRIVATE.md)**.

---

## Documents

| Doc | Description |
|-----|-------------|
| [architecture/OVERVIEW.md](architecture/OVERVIEW.md) | Stack & order/deposit/withdraw flows (public level) |
| [architecture/GOLDEN-RULES.md](architecture/GOLDEN-RULES.md) | Non-negotiable trading invariants |
| [contracts/DEPLOYMENTS.md](contracts/DEPLOYMENTS.md) | **Deployed mainnet addresses** + explorer links |
| [contracts/AUDIT-STATUS.md](contracts/AUDIT-STATUS.md) | Honest audit status (firm audit pending) |
| [product/OVERVIEW.md](product/OVERVIEW.md) | Products & client surfaces |
| [security/PRINCIPLES.md](security/PRINCIPLES.md) | Auth, ledger, risk, audit posture |
| [legal/RISK-DISCLOSURE.md](legal/RISK-DISCLOSURE.md) | Trading risk summary |
| [PUBLIC-VS-PRIVATE.md](PUBLIC-VS-PRIVATE.md) | Boundary for partners & auditors |

---

## Design posture (summary)

```
Client (Web / iOS)
    → Gateway (auth: JWT / EIP-712)
    → Pre-trade risk  ──reject──► evt.order.rejected
    → Matching (price–time)     ► evt.trade.executed
    → Double-entry ledger       ► positions / balances
    → On-chain settlement (vault / fees)
```

**Matching never updates balances.**  
**Balances change only via append-only ledger entries.**  
**Risk checks run before an order can rest on the book.**

---

## Verification for partners

| Signal | Where |
|--------|--------|
| Live product | https://99x.exchange |
| Mobile app | App Store listing `com.99x.app` |
| On-chain contracts | Verified deployments (Arbitrum / multi-chain vaults) — ask for address list under NDA if needed |
| Source of trading core | Private repository — available under NDA / security review |

---

## License

Documentation © 963x Labs / 99X.  
All rights reserved unless a file states otherwise.  
**No grant of rights to production source code.**
