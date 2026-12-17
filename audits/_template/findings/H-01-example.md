# [H-01] Missing signer check on `withdraw` allows any account to drain the vault

**Severity:** High
**Category:** Access Control
**Location:** `programs/vault/src/instructions/withdraw.rs:42`
**Status:** Verified

---

## Summary

The `withdraw` instruction checks that `user` is a valid system account but
does **not** require it to be a signer, nor does it check that
`user.key() == vault.authority`. Any account can therefore call `withdraw`
and drain the vault.

## Vulnerability details

The handler is:

```rust
pub fn withdraw(ctx: Context<Withdraw>, amount: u64) -> Result<()> {
    let vault = &mut ctx.accounts.vault;
    vault.total -= amount;   // (1) unchecked subtraction
    // …lamport transfer…
    Ok(())
}
```

The `Withdraw` accounts struct:

```rust
#[derive(Accounts)]
pub struct Withdraw<'info> {
    #[account(mut)]
    pub vault: Account<'info, Vault>,
    pub user: SystemAccount<'info>,   // ← no Signer, no has_one
}
```

`user` is a `SystemAccount`, not a `Signer`, so the runtime does not require
a signature. `vault.authority` is never compared to `user.key()`. The result:
any account at all can invoke `withdraw` and take funds from the vault.

## Impact

Total loss of funds for every vault created by this program. An attacker can
loop through all vault PDAs and withdraw the full balance of each.

## Proof of concept

See [`../poc/withdraw-exploit.rs`](../poc/withdraw-exploit.rs).

```rust
// Minimal repro: an unrelated attacker keypair drains the vault.
let attacker = Keypair::new();
let ix = withdraw_ix(&vault_pda, &attacker.pubkey(), vault.total);
send_transaction(&[ix], &[&attacker]); // succeeds — attacker is not the authority
```

Run: `anchor test --test withdraw_exploit`.

## Recommendation

Require both signer and authority:

```rust
#[derive(Accounts)]
pub struct Withdraw<'info> {
    #[account(mut, has_one = authority)]
    pub vault: Account<'info, Vault>,
    pub authority: Signer<'info>,
}
```

Additionally, replace `vault.total -= amount` with
`vault.total = vault.total.checked_sub(amount).ok_or(Error::Overflow)?;`
to address the unchecked subtraction at the same site.

## References

- Anchor `has_one` documentation
- [`methodology/solana-checklist.md`](../../../methodology/solana-checklist.md) — question 1, 2, 3
