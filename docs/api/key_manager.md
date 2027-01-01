# key_manager Contract API Reference

## Contract Purpose

Derives, rotates, and recovers hierarchical keys with policy enforcement and audit trails.

## Public Functions

The interface below is taken from `contracts/key_manager/src`.

### `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, identity_contract: Address, )` | `Result<(), ContractError>` |
| `pause(env: Env, admin: Address)` | `Result<(), ContractError>` |
| `unpause(env: Env, admin: Address)` | `Result<(), ContractError>` |
| `is_paused(env: Env)` | `bool` |
| `set_identity_contract( env: Env, caller: Address, identity_contract: Address, )` | `Result<(), ContractError>` |
| `set_key_age_strict( env: Env, caller: Address, strict: bool, )` | `Result<(), ContractError>` |
| `is_key_age_strict(env: Env)` | `bool` |
| `get_overdue_keys(env: Env, start: u32, limit: u32)` | `Vec<BytesN<32>>` |
| `create_master_key( env: Env, caller: Address, key_type: KeyType, policy: KeyPolicy, rotation_interval: u64, key_bytes: BytesN<32>, )` | `Result<BytesN<32>, ContractError>` |
| `derive_key( env: Env, caller: Address, parent_id: BytesN<32>, child_level: KeyLevel, index: u32, hardened: bool, key_type: KeyType, policy: KeyPolicy, rotation_interval: u64, )` | `Result<BytesN<32>, ContractError>` |
| `use_key( env: Env, caller: Address, key_id: BytesN<32>, operation: Symbol, )` | `Result<BytesN<32>, ContractError>` |
| `derive_record_key( env: Env, key_id: BytesN<32>, record_id: u64, )` | `Result<DerivedKey, ContractError>` |
| `derive_record_key_with_version( env: Env, key_id: BytesN<32>, record_id: u64, version: u32, )` | `Result<DerivedKey, ContractError>` |
| `rotate_key(env: Env, caller: Address, key_id: BytesN<32>)` | `Result<u32, ContractError>` |
| `revoke_key(env: Env, caller: Address, key_id: BytesN<32>)` | `Result<(), ContractError>` |
| `attest_key(env: Env, key_id: BytesN<32>)` | `Result<BytesN<32>, ContractError>` |
| `initiate_recovery( env: Env, guardian: Address, key_id: BytesN<32>, new_key: BytesN<32>, )` | `Result<(), ContractError>` |
| `approve_recovery( env: Env, guardian: Address, key_id: BytesN<32>, )` | `Result<(), ContractError>` |
| `execute_recovery( env: Env, caller: Address, key_id: BytesN<32>, )` | `Result<u32, ContractError>` |
| `cancel_recovery( env: Env, caller: Address, key_id: BytesN<32>, )` | `Result<(), ContractError>` |
| `get_recovery_request(env: Env, key_id: BytesN<32>)` | `Option<RecoveryRequest>` |
| `get_key_record(env: Env, key_id: BytesN<32>)` | `Option<KeyRecord>` |
| `get_key_version(env: Env, key_id: BytesN<32>, version: u32)` | `Option<KeyVersion>` |
| `get_audit_entry(env: Env, seq: u64)` | `Option<AuditEntry>` |
| `get_audit_tail(env: Env)` | `Option<BytesN<32>>` |

## Error Codes

### `ContractError`

```text
NotInitialized = 1
AlreadyInitialized = 2
Unauthorized = 3
KeyNotFound = 4
InvalidHierarchy = 5
InvalidPolicy = 6
PolicyViolation = 7
RotationNotDue = 8
RecoveryAlreadyActive = 9
RecoveryNotActive = 10
NotAGuardian = 11
AlreadyApproved = 12
InsufficientApprovals = 13
CooldownNotExpired = 14
KeyRevoked = 15
KeyOverdue = 16
Paused = 16
```

## Source

- [`contracts/key_manager/README.md`](../../contracts/key_manager/README.md)
- [`contracts/key_manager/API.md`](../../contracts/key_manager/API.md)
