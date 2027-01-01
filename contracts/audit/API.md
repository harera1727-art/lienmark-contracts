# audit public interface

Stores tamper-evident audit log segments and entries with hash-chain verification.

This file lists the public functions found in `contracts/audit/src` at the current revision. Signatures come directly from the source files.

## `src/contract.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), AuditContractError>` |
| `create_segment(env: Env, segment_id: Symbol)` | `Result<(), Error>` |
| `append_entry( env: Env, segment_id: Symbol, actor: Address, action: Symbol, target: Symbol, result: Symbol, )` | `Result<u64, Error>` |
| `get_entries_page( env: Env, segment_id: Symbol, start: u32, limit: u32, )` | `Result<Vec<AuditLogEntry>, Error>` |
| `get_entries(env: Env, segment_id: Symbol)` | `Result<Vec<AuditLogEntry>, Error>` |
| `get_entries_range( env: Env, segment_id: Symbol, from_seq: u64, to_seq: u64, limit: u32, )` | `Result<Vec<AuditLogEntry>, Error>` |
| `get_entries_by_time( env: Env, segment_id: Symbol, from_ts: u64, to_ts: u64, limit: u32, )` | `Result<Vec<AuditLogEntry>, Error>` |
| `get_entry_count(env: Env, segment_id: Symbol)` | `Result<u64, Error>` |
| `verify_identity( env: Env, identity_contract: Address, actor: Address, method: Symbol, )` | `Result<bool, Error>` |
| `check_vault_balance( env: Env, vault_contract: Address, account: Address, method: Symbol, )` | `Result<i128, Error>` |
| `check_compliance( env: Env, compliance_contract: Address, action: Symbol, method: Symbol, )` | `Result<bool, Error>` |
| `append_entry_with_checks( env: Env, segment_id: Symbol, actor: Address, action: Symbol, target: Symbol, result: Symbol, identity_contract: Address, identity_method: Symbol, vault_contract: Address, vault_method: Symbol, compliance_contract: Address, compliance_action: Symbol, compliance_method: Symbol, )` | `Result<u64, Error>` |
| `compute_entry_leaf_hash(env: Env, entry: AuditLogEntry)` | `BytesN<32>` |
| `checkpoint(env: Env, segment_id: Symbol)` | `Result<BytesN<32>, Error>` |
| `get_latest_checkpoint(env: Env, segment_id: Symbol)` | `Result<CheckpointRecord, Error>` |
| `get_checkpoints(env: Env, segment_id: Symbol)` | `Result<Vec<CheckpointRecord>, Error>` |
| `get_inclusion_proof( env: Env, segment_id: Symbol, sequence: u64, )` | `Result<Vec<BytesN<32>>, Error>` |
| `verify_inclusion( env: Env, leaf_hash: BytesN<32>, leaf_index: u64, tree_size: u64, siblings: Vec<BytesN<32>>, root: BytesN<32>, )` | `bool` |

## Error types

### `AuditContractError`

```text
AlreadyInitialized = 1
SegmentNotFound = 2
SegmentAlreadyExists = 3
IdentityCheckFailed = 4
VaultBalanceInsufficient = 5
ComplianceCheckFailed = 6
NoCheckpoints = 7
EntryNotFound = 8
```

## Related documents

- [`README.md`](README.md)
- [`docs/api/audit.md`](../../docs/api/audit.md)
