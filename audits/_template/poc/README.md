# Proofs of Concept

One file per finding, named after the finding: `withdraw-exploit.rs`,
`reentrancy-test.ts`, etc.

Every PoC must:

1. Compile and run without manual edits (`cargo test` or `anchor test`).
2. Reproduce the exploit against the **stated commit**.
3. Fail (or pass with an assertion showing the exploit) when the fix is applied.

Include a short header in each file:

```
// Reproduces: H-01 (missing signer check)
// Commit: abc1234
// Run: anchor test --test withdraw_exploit
// Expected: succeeds — attacker drains vault without authority
```
