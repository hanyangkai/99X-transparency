# Security principles (public)

## Authentication & signing

- User trading intents use **EIP-712** typed data where required for external wallets.  
- Custodial / email sessions use server-issued tokens — **private keys are not stored in the web client for those flows**.  
- Optional **trading agent** approval reduces per-order wallet popups after a one-time approve.

## Money safety

- **Append-only ledger** — no silent balance edits.  
- **Pre-trade risk** before orderbook admission.  
- Matching does not mutate balances (see golden rules).  
- Withdrawals are gated by withdrawable balance and server-side checks.

## Operational security (stated without runbooks)

- Secrets live in environment / vault systems — never in this public repo.  
- Production monorepo remains **private**.  
- Admin and internal automation endpoints are not documented here.

## What we will not publish publicly

- Unpatched vulnerability details  
- Exact rate-limit bypass notes  
- Full admin capability matrix  
- Operator key ceremonies  

Security researchers: use responsible disclosure via the contacts on https://99x.exchange (support / security channel).
