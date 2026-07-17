# Architecture overview (public)

High-level view of the 99X production system.  
**No hostnames, ports of internal services, or proprietary algorithm details.**

## Clients

| Client | Role |
|--------|------|
| Web | Next.js trading UI |
| iOS | Native SwiftUI app (`com.99x.app`) |
| API consumers | Authenticated REST + market WebSocket |

## Logical layers

```
┌──────────────────────────────────────────┐
│  Clients (Web / iOS)                     │
└──────────────────┬───────────────────────┘
                   │ TLS
┌──────────────────▼───────────────────────┐
│  Edge / API gateway                      │
│  Auth · rate limits · public routes      │
└──────────────────┬───────────────────────┘
                   │
     ┌─────────────┼─────────────┐
     ▼             ▼             ▼
┌─────────┐  ┌──────────┐  ┌────────────┐
│ Risk    │  │ Matching │  │ Market data│
│ pre-trade│  │ engine   │  │ (WS/book)  │
└────┬────┘  └────┬─────┘  └────────────┘
     │            │
     └─────┬──────┘
           ▼
┌─────────────────────┐
│ Ledger + positions  │  (append-only money truth)
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ On-chain settlement │  Vaults · fees · multi-chain deposits
└─────────────────────┘
```

## Tech stack (names only)

| Layer | Choice |
|-------|--------|
| API | Node.js |
| Primary data | SQLite (hot path) + PostgreSQL |
| Cache / pub | Redis |
| Command bus | Kafka (`cmd.*` / `evt.*`) |
| Matching | Dedicated off-chain engines (TS + Rust path) |
| Contracts | Solidity (Arbitrum + multi-chain deposit vaults) |
| Mobile | SwiftUI |
| Web | Next.js |

## Public flows (simplified)

### Place order

1. Client signs / authenticates (EIP-712 or custodial session).  
2. Gateway accepts order command.  
3. **Pre-trade risk** — reject or continue.  
4. Matching — rest or fill.  
5. Ledger + position update from trade events.  
6. Clients receive WS / poll updates.

### Deposit

1. User sends assets to vault / deposit address.  
2. Indexer credits ledger after confirmation rules.  
3. Balance available for trading per product rules.

### Withdraw

1. User requests withdraw within withdrawable balance.  
2. Backend validates + risk checks.  
3. On-chain payout via operator / relayer model (details under NDA).

## What we deliberately omit

- Exact Kafka topic schemas beyond naming convention  
- Matching micro-optimizations and bot quoting logic  
- Database DDL and internal account ID schemes  
- Operator key ceremony and Safe transaction packs  

Ask for a private diligence pack if you need those under NDA.
