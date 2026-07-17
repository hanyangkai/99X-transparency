# Public vs private

This document defines what 99X publishes for transparency and what stays closed.

## Public (this repository)

| Allowed | Examples |
|---------|----------|
| Product narrative | Perps, Spot, Prediction, DeFi, iOS/Web |
| Architecture principles | Event bus topics *names* at cmd/evt level, golden rules |
| **Deployed contract addresses** | Mainnet / L2 vaults, token, Safe — explorer links |
| Audit honesty | Firm audit status (including “not yet”) |
| Security principles | EIP-712, pre-trade risk, double-entry, no raw key storage in clients |
| Legal summaries | Risk disclosure, listing standards (non-operational) |
| External links | Production site, App Store |

## Private (never in this repo)

| Forbidden | Why |
|-----------|-----|
| Matching engine / orderbook implementation | Core IP; attack surface if fully open |
| Ledger mutators, settlement internals | Financial integrity; abuse if reverse-engineered naively |
| Production Docker / compose / CI secrets | Direct compromise risk |
| VPS / Cloudflare / vault operator runbooks | Infra takeover |
| Admin, bot, internal-bot auth paths | Privilege escalation |
| Full API surface beyond public client needs | Recon for attackers |
| Keys, `.env`, wallet mnemonics, fee-payout PKs | Immediate fund risk |
| Grant emails, audit vendor contacts, partner lists | Privacy / BD |
| Penetration findings with unfixed exploits | Weaponization |
| Exact hostnames, IPs, DB schemas of prod | Targeting |

## Partner access paths

| Need | Path |
|------|------|
| Marketing / BD diligence | This public repo + live site |
| Technical diligence (shallow) | Architecture docs here + demo accounts |
| Security / code audit | Private monorepo under **NDA** + scoped read access |
| Smart-contract review | Verified explorers + optional private contract pack |

## Policy

1. **Do not** flip the production monorepo to `public`.  
2. **Do not** mirror `backend/`, `off-chain-engine/`, `vault/`, or deploy folders here.  
3. Any future “open source SDK” must be a **separate** package with a red-team pass.  
4. When in doubt: keep it private.
