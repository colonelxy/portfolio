# Agent Security Framework

For protocols where an **LLM or autonomous agent** holds signing authority
or triggers on-chain execution.

The trust boundary is not just "does the program validate accounts." It is:

```
   user input
        │
        ▼
   ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
   │   LLM   │ ──▶ │  tool   │ ──▶ │ program │ ──▶ │  state  │
   │ reason  │     │  layer  │     │ on-chain│     │ accounts│
   └─────────┘     └─────────┘     └─────────┘     └─────────┘
        │              │                │
        │         (MCP/API)          (Solana)
        │
   interpretation        automation            memory
   gap                   surface               persistence
```

Three properties make agents different from pure contracts:

1. **Interpretation gap** — the LLM can misread the user's intent.
2. **Automation surface** — the agent can execute without a human gate.
3. **Memory persistence** — corrupted context carries across transactions.

## The audit questions

### At the LLM layer

- [ ] Can untrusted data enter the LLM context? (event logs, transaction metadata, oracle reports, user-controlled strings)
- [ ] Is there indirect prompt injection via serialized data?
- [ ] Can the LLM's output be predicted/modified by an attacker?

### At the tool layer

- [ ] Are tool calls validated against a schema?
- [ ] Is there a **deterministic policy verifier** between the LLM's reasoning and the tool call?
- [ ] Does the policy verifier run on-chain (attested) or only off-chain?
- [ ] Can a malformed tool call reach the on-chain program?

### At the program layer

- [ ] Standard Solana checklist applies (see `solana-checklist.md`)
- [ ] Does the program distinguish "human-authorized" from "agent-authorized" calls?
- [ ] Is the agent's signer key distinct from any human's key?

### At the state layer

- [ ] Does corrupted context persist across transactions and change subsequent behavior?
- [ ] Is there a record of what the agent did, for post-hoc audit?
- [ ] Can an attacker poison the agent's memory through a prior transaction?

## The policy gate

**PACE (Policy-Attested Contract Execution)** is the pattern to look for:
a deterministic verifier interposed between the LLM's output and on-chain
execution. The verifier is not an LLM — it is a deterministic function that
checks the LLM's proposed action against a policy.

**Audit question:** does the protocol have an equivalent gate? If the agent
can go from "LLM says so" to "transaction signed" without an independent
deterministic check, that is a finding.

## What pure smart-contract audits miss

- Prompt injection through on-chain data (a malicious event payload that
  the agent reads and re-interprets)
- Missing policy gate — the LLM's output is treated as an authorized action
- Identity confusion — the agent's on-chain signer is not the principal
  that authorized the action
- Memory poisoning — a prior transaction corrupts the agent's persistent context

## References

- PACE: policy-attested contract execution
- Multi-agent adversarial audit frameworks (specialist agents per vulnerability class)
- Solana Attestation Service (for on-chain policy attestations)
