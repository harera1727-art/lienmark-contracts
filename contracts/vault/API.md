# vault public interface

Stores per-owner recovery vaults with guardians, key rotation, deadman release, and multi-asset balances.

This file lists the public functions found in `contracts/vault/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, identity_contract: Address, )` | `Result<(), VaultError>` |
| `pause(env: Env, admin: Address)` | `Result<(), VaultError>` |
| `unpause(env: Env, admin: Address)` | `Result<(), VaultError>` |
| `is_paused(env: Env)` | `bool` |
| `configure_vault( env: Env, owner: Address, threshold: u32, shard_count: u32, emergency_threshold: u32, inactivity_timeout_secs: u64, data_ref_hash: String, secret_seed: BytesN<32>, grace_period_secs: Option<u64>, )` | `Result<VaultSnapshot, VaultError>` |
| `reconstruct_key( env: Env, requester: Address, owner: Address, shares: Vec<VaultShare>, )` | `Result<BytesN<32>, VaultError>` |
| `submit_emergency_approval( env: Env, guardian: Address, owner: Address, )` | `Result<(), VaultError>` |
| `emergency_reconstruct(env: Env, owner: Address)` | `Result<BytesN<32>, VaultError>` |
| `rotate_key( env: Env, owner: Address, new_seed: BytesN<32>, )` | `Result<RotationEvent, VaultError>` |
| `touch_activity(env: Env, owner: Address)` | `Result<(), VaultError>` |
| `trigger_deadman_release(env: Env, owner: Address)` | `Result<bool, VaultError>` |
| `get_grace_period(env: Env, owner: Address)` | `u64` |
| `migrate_vault(env: Env, owner: Address)` | `Result<(), VaultError>` |
| `get_vault(env: Env, owner: Address)` | `Result<VaultRecord, VaultError>` |
| `get_vault_record(env: &Env, owner: &Address)` | `Result<VaultRecord, VaultError>` |
| `add_supported_asset(env: Env, admin: Address, asset: Address)` | `Result<(), VaultError>` |
| `remove_supported_asset( env: Env, admin: Address, asset: Address, )` | `Result<(), VaultError>` |
| `get_supported_assets(env: Env)` | `Vec<Address>` |
| `is_supported_asset(env: Env, asset: Address)` | `bool` |
| `deposit( env: Env, owner: Address, asset: Address, amount: i128, )` | `Result<LedgerEntry, VaultError>` |
| `withdraw( env: Env, owner: Address, asset: Address, amount: i128, to: Address, )` | `Result<LedgerEntry, VaultError>` |
| `transfer_between_vaults( env: Env, from: Address, to: Address, asset: Address, amount: i128, )` | `Result<TransferReceipt, VaultError>` |
| `get_balance(env: Env, owner: Address, asset: Address)` | `i128` |
| `get_balances(env: Env, owner: Address)` | `Vec<AssetBalance>` |
| `get_total_balance(env: Env, asset: Address)` | `i128` |
| `get_ledger_entry_count(env: Env, owner: Address)` | `u64` |
| `get_ledger_entry(env: Env, owner: Address, seq: u64)` | `Option<LedgerEntry>` |
| `get_ledger_entries( env: Env, owner: Address, start: u64, limit: u32, )` | `Vec<LedgerEntry>` |

## Error types

### `VaultError`

```text
NotInitialized = 1
AlreadyInitialized = 2
Unauthorized = 3
InvalidConfig = 4
VaultNotFound = 5
InsufficientShares = 6
InvalidShare = 7
EmergencyThresholdNotMet = 8
DeadmanNotReady = 9
UnsupportedAsset = 10
InvalidAmount = 11
InsufficientBalance = 12
SelfTransfer = 13
AssetLimitReached = 14
DepositNotReceived = 15
Paused = 16
```

## Related documents

- [`README.md`](README.md)
- [`docs/api/vault.md`](../../docs/api/vault.md)
