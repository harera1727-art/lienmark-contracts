# cross_chain public interface

Validates cross-chain messages and proofs for asset and identity bridging.

This file lists the public functions found in `contracts/cross_chain/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), CrossChainError>` |
| `add_relayer(env: Env, caller: Address, relayer: Address)` | `Result<(), CrossChainError>` |
| `is_relayer(env: Env, address: Address)` | `bool` |
| `map_identity( env: Env, caller: Address, foreign_chain: String, foreign_address: String, local_address: Address, )` | `Result<(), CrossChainError>` |
| `get_local_address( env: Env, foreign_chain: String, foreign_address: String, )` | `Option<Address>` |
| `process_message( env: Env, caller: Address, message_id: Bytes, message: CrossChainMessage, vision_contract: Address, )` | `Result<(), CrossChainError>` |
| `export_record( env: Env, record_id: BytesN<32>, fields: Option<soroban_sdk::Vec<Symbol>>, )` | `ExportPackage` |
| `import_record( env: Env, package: ExportPackage, anchored_root: BytesN<32>, )` | `Result<(), BridgeError>` |
| `anchor_state_root( env: Env, caller: Address, root: BytesN<32>, chain_id: Symbol, )` | `Result<(), CrossChainError>` |
| `get_latest_root(env: Env, chain_id: Symbol)` | `Option<StateRootAnchor>` |
| `share_clinical_record( env: Env, patient: Address, message: ClinicalShareMessage, ciphertext: Bytes, vision_contract: Address, )` | `Result<BytesN<32>, CrossChainError>` |
| `verify_clinical_share( env: Env, message: ClinicalShareMessage, ciphertext: Bytes, )` | `Result<(), CrossChainError>` |
| `get_share_audit(env: Env, sequence: u64)` | `Option<ShareAuditEntry>` |
| `get_share_audit_count(env: Env)` | `u64` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/cross_chain.md`](../../docs/api/cross_chain.md)
