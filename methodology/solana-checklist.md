# Solana Audit Checklist

Run this against **every instruction handler**. Each answer is either
"verified" or "finding candidate."

## 1. Accounts — are they validated?

- [ ] Every account: owner check (is it owned by this program, or by the expected program?)
- [ ] Every typed account: discriminator / type check (`Account<'info, T>`)
- [ ] Every PDA: re-derived and compared (`seeds = [...]` or explicit `find_program_address`)
- [ ] Every signer: `Signer<'info>` or `is_signer` check
- [ ] Every program account: `Program<'info, X>` (program ID verified), not `AccountInfo`

## 2. Signers — who authorized this action?

- [ ] The account whose authority is being exercised is a signer
- [ ] `has_one = X` checks **equality**, not signature — pair with `Signer` on `X`
- [ ] No `has_one` on an account that is not a signer unless the design explicitly intends it

## 3. PDAs — are seeds correct and checked?

- [ ] Every PDA has a `seeds = [...]` constraint
- [ ] Seeds are unique per logical entity (user, mint, position)
- [ ] No seed is attacker-controlled without validation
- [ ] The bump is stored or re-derived consistently

## 4. Arithmetic — is every operation checked?

- [ ] Every `+`, `-`, `*`, `/` on amounts, balances, timestamps, counters: `checked_`
- [ ] Every `as` on those values: what guarantees the target type fits?
- [ ] Every division: divisor nonzero, rounding direction favors the protocol
- [ ] No `unwrap` on `checked_add`/`checked_sub` results

## 5. Failure paths — is failure explicit?

- [ ] Every `.unwrap()`, `.expect()`, `panic!` — reachable by attacker input?
- [ ] Every `_ => {}`, `_ => Ok(())` — silently accepting unknown input?
- [ ] Every `if let` without `else` — silent no-op on non-match?
- [ ] Every error path returns a distinguishable error

## 6. CPI — is the target verified, are privileges safe?

- [ ] Every CPI target is `Program<'info, X>` (not `AccountInfo`)
- [ ] Signer privileges flowing through the CPI are within the user's intent
- [ ] PDA signers: seeds correct, not attacker-influenceable
- [ ] CPI failures propagate (`?`, no swallowed errors)

## 7. State updates — is everything consistent?

- [ ] Every `&mut` account: all fields that should change, change
- [ ] No `clone()` on an account struct followed by mutation (state won't persist)
- [ ] The protocol's invariant still holds after the instruction
- [ ] No field left stale relative to another field it depends on

## 8. Compute — can an attacker exhaust it?

- [ ] Every loop bound is protocol-imposed, not attacker-controlled
- [ ] No `clone()` / `.to_vec()` / `format!` in a hot path
- [ ] No CPI in a loop over attacker-sized input
- [ ] No large stack arrays (>4 KB) or recursion

## 9. RWA specifics

- [ ] Token-2022 extensions: which are enabled, who holds each authority?
- [ ] Permanent delegate: who can move/burn any holder's tokens?
- [ ] Freeze authority: who can freeze/thaw, and is it exercised correctly?
- [ ] Transfer hook: what does it CPI into, and is the program ID verified?
- [ ] Confidential transfers: what is and is not auditable?

## 10. Agent specifics

- [ ] Is there a deterministic policy gate between LLM output and on-chain execution?
- [ ] Can prompt injection via event data, oracle reports, or transaction metadata reach the handler?
- [ ] Is the agent's on-chain signer verified against the authorizing principal?
- [ ] Does corrupted memory / context persist across transactions and change behavior?

---

## Naming the gap

When a handler fails a question, write the finding as:

> **Assumption:** the handler assumes [X].
> **Reality:** nothing enforces [X].
> **Exploit:** an attacker passes [Y], causing [Z].
> **Fix:** add [check].
