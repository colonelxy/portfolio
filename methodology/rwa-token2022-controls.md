# RWA / Token-2022 Control Matrix

For RWA tokens built on Token-2022. The security model is **on-chain
Token-2022 extensions + off-chain legal/custody/compliance assumptions**.

Both must be audited.

## Token-2022 extensions — control matrix

| Extension | Who can call | What state changes | What assumption it breaks |
|---|---|---|---|
| **Permanent delegate** | The delegate (set at mint) | Can move/burn any holder's tokens | "Self-custody" — holder cannot revoke it. Audited as a trust assumption on the issuer. |
| **Freeze authority** | The freeze authority | Can freeze/thaw any token account | "Tokens are transferable" — a frozen account cannot send. Check who holds it and what triggers freeze. |
| **Transfer hook** | Invoked on every transfer | Runs arbitrary program with the transfer's accounts | CPI depth, reentrancy if the hook program ID is not verified. **Check the program ID is pinned.** |
| **Confidential transfers** | The sender/recipient (with ZK proofs) | Transfer amounts are encrypted | Auditability — amounts are not visible. Verify the ZK verifier program ID and version. |
| **Allowlist / denylist** | The list authority | Can add/remove accounts | Governance capture — check who holds the list authority and the update path. |
| **Mint close authority** | The authority | Can close the mint | Supply invariant — a closed mint cannot be reopened. |

## The audit questions

### For each extension enabled on the mint

- [ ] **Who holds the authority?** — list the pubkey and what controls it (multisig, timelock, EOA)
- [ ] **Can it be changed?** — is there an update authority, and how is it constrained?
- [ ] **What is the worst-case action?** — permanent delegate can steal any balance, freeze authority can stop all transfers
- [ ] **What assumption does the issuer's marketing rely on?** — "self-custody" is false if a permanent delegate exists

### For the RWA protocol (not just the mint)

- [ ] **Asset–token mismatch** — does each token map 1:1 to an off-chain asset?
- [ ] **Oracle failure** — how is the off-chain price sourced? What if the oracle is stale or wrong?
- [ ] **Custody** — who holds the underlying asset? What is the legal wrapper?
- [ ] **Redemption liquidity** — can holders redeem, and who provides the liquidity?
- [ ] **Off-chain legal enforceability** — is the token a legal claim, or a marketing promise?

### MPL-3643 / permissioned-token pattern

For permissioned RWA tokens built on Token-2022, check the separation:

- **Identity** — who is verified, and by whom?
- **Compliance rules** — enforced by which program? Is the program ID pinned?
- **Freeze authority** — separated from the token admin, or the same entity?
- **Attestation** — is on-chain attestation (Solana Attestation Service) used to bind identity to accounts?

## The critical distinction

A pure smart-contract audit will find **code bugs** in the RWA program.
It will not find:

- A permanent delegate that silently contradicts "self-custody" marketing
- An off-chain custody arrangement that cannot be enforced
- A redemption promise that has no liquidity behind it

**An RWA auditor must audit both.**

## References

- Token-2022 extensions
- MPL-3643 (permissioned RWA standard on Solana)
- Solana Attestation Service
- SILV incident — permanent delegate control
