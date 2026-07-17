# Golden rules (trading integrity)

These rules are the public contract for how 99X treats money and orders.  
Implementation lives in the private monorepo; the rules themselves are stated here for partners.

## 1. Event-only state updates

Material trading state changes are driven by a command → event pipeline  
(e.g. `cmd.order.place` → risk → match → `evt.trade.executed` / `evt.order.rejected`).

Services do not silently mutate another service’s balances via ad-hoc RPC.

## 2. Double-entry ledger

Every trade produces **at least four** ledger entries (illustrative):

1. Debit taker quote  
2. Credit maker quote  
3. Fee debit (taker)  
4. Fee credit (exchange fee account)

The ledger is **append-only**. Account balance is derived from entries — not a free-floating counter.

## 3. Matching ≠ balance updater

The matching engine:

- Accepts orders into the book  
- Matches with price–time priority  
- Emits trade events  

It does **not** write user balances or positions directly. Settlement / ledger consumers do.

## 4. Pre-trade risk before the book

Before an order can rest on the book:

- Available margin ≥ initial margin required  
- Leverage ≤ market max  
- Position / order limits enforced  

Failures emit rejection events; the order never reaches matching.

## 5. Ops config is pull-based

Trading bots and safety agents **poll** configuration.  
They do not push arbitrary risk parameters upstream.

---

These rules align 99X with Hyperliquid-grade off-chain exchange expectations while keeping proprietary engines private.
