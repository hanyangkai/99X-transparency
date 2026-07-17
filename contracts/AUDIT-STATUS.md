# Smart contract audit status

Honest status for partners — no marketing fluff.

## Summary

| Layer | External firm audit | Internal review | On-chain verified source |
|-------|---------------------|-----------------|---------------------------|
| 99X Token (Ethereum) | ❌ Not yet | ✅ Checklist | ✅ Etherscan |
| Vesting Vault (Ethereum) | ❌ Not yet | ✅ [Self-audit checklist](#vesting-self-audit) | ✅ Etherscan |
| PerpDEX Vault / Diamond / fees (Arbitrum) | ❌ Not yet | 🟡 Deploy + ops review | 🟡 Verify case-by-case on Arbiscan |
| DepositVault multi-chain | ❌ Not yet | 🟡 Deploy review | 🟡 Per explorer |

**Bottom line:** Contracts are **deployed and usable in production paths**, but **99X has not published a completed third-party security audit report** for the full suite. Treat “audited” filenames in private deploy artifacts as **internal snapshots**, not firm audit certificates.

## Vesting self-audit (internal)

Scope: vesting vault + token mint caps · **not** a substitute for Trail of Bits / OZ / Spearbit / etc.

Covered internally:

- Reentrancy guards on release/revoke  
- Over-allocation checks  
- Double-claim prevention  
- `onlyOwner` (Safe) on privileged paths  
- Non-upgradeable vault  
- Max supply enforcement on mint  

Residual (accepted until external audit):

- Multisig centralization (by design for early ops)  
- Revocable team schedules  
- No formal firm report yet — **recommended before large public sale / large TVL marketing**

## Partner ask

| You need | We provide |
|----------|------------|
| Addresses to verify | [DEPLOYMENTS.md](DEPLOYMENTS.md) |
| Firm audit PDF | Not available yet — engage under NDA when scheduled |
| Source for review | Private repo under NDA |

## Roadmap note

When a third-party audit completes, this folder will add:

- Firm name + date  
- Report PDF or public URL  
- Scope (contracts + commit hash)  
- Severity summary (no unfixed critical details if still private disclosure window)
