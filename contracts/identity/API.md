# identity public interface

Manages DIDs, verifiable credentials, delegates, and social recovery.

This file lists the public functions found in `contracts/identity/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, owner: Address)` | `Result<(), RecoveryError>` |
| `create_did(env: Env, owner: Address, did: String)` | `Result<(), RecoveryError>` |
| `resolve_did(env: Env, did: String)` | `Option<DidDocument>` |
| `update_did(env: Env, owner: Address, did: String)` | `Result<(), RecoveryError>` |
| `deactivate_did(env: Env, owner: Address, did: String)` | `Result<(), RecoveryError>` |
| `add_did_key( env: Env, owner: Address, did: String, key_id: String, key_type: DidKeyType, public_key: Bytes, purposes: u32, )` | `Result<(), RecoveryError>` |
| `remove_did_key( env: Env, owner: Address, did: String, key_id: String, )` | `Result<(), RecoveryError>` |
| `add_did_service( env: Env, owner: Address, did: String, service_id: String, service_type: String, endpoint: String, )` | `Result<(), RecoveryError>` |
| `remove_did_service( env: Env, owner: Address, did: String, service_id: String, )` | `Result<(), RecoveryError>` |
| `get_did_keys(env: Env, did: String)` | `Vec<DidKey>` |
| `get_did_services(env: Env, did: String)` | `Vec<DidService>` |
| `resolve_did_document(env: Env, did: String)` | `Result<DidResolution, RecoveryError>` |
| `add_guardian(env: Env, caller: Address, guardian: Address)` | `Result<(), RecoveryError>` |
| `remove_guardian( env: Env, caller: Address, guardian: Address, )` | `Result<(), RecoveryError>` |
| `set_recovery_threshold( env: Env, caller: Address, threshold: u32, )` | `Result<(), RecoveryError>` |
| `initiate_recovery( env: Env, guardian: Address, owner: Address, new_address: Address, )` | `Result<(), RecoveryError>` |
| `approve_recovery( env: Env, guardian: Address, owner: Address, )` | `Result<(), RecoveryError>` |
| `execute_recovery( env: Env, caller: Address, owner: Address, )` | `Result<Address, RecoveryError>` |
| `cancel_recovery(env: Env, caller: Address)` | `Result<(), RecoveryError>` |
| `is_owner_active(env: Env, owner: Address)` | `bool` |
| `get_guardians(env: Env, owner: Address)` | `Vec<Address>` |
| `is_guardian(env: Env, owner: Address, guardian: Address)` | `bool` |
| `get_recovery_threshold(env: Env, owner: Address)` | `u32` |
| `get_recovery_request(env: Env, owner: Address)` | `Option<RecoveryRequest>` |
| `prepare_add_guardian( env: Env, caller: Address, guardian: Address, )` | `Result<(), RecoveryError>` |
| `commit_add_guardian( env: Env, caller: Address, guardian: Address, )` | `Result<(), RecoveryError>` |
| `rollback_add_guardian( env: Env, caller: Address, guardian: Address, )` | `Result<(), RecoveryError>` |
| `prepare_remove_guardian( env: Env, caller: Address, guardian: Address, )` | `Result<(), RecoveryError>` |
| `commit_remove_guardian( env: Env, caller: Address, guardian: Address, )` | `Result<(), RecoveryError>` |
| `rollback_remove_guardian( env: Env, caller: Address, guardian: Address, )` | `Result<(), RecoveryError>` |
| `prepare_set_recovery_threshold( env: Env, caller: Address, threshold: u32, )` | `Result<(), RecoveryError>` |
| `commit_set_recovery_threshold( env: Env, caller: Address, threshold: u32, )` | `Result<(), RecoveryError>` |
| `rollback_set_recovery_threshold( env: Env, caller: Address, _threshold: u32, )` | `Result<(), RecoveryError>` |
| `set_zk_verifier( env: Env, caller: Address, verifier_id: Address, )` | `Result<(), RecoveryError>` |
| `get_zk_verifier(env: Env)` | `Option<Address>` |
| `verify_zk_credential( env: Env, user: Address, resource_id: BytesN<32>, proof_a: soroban_sdk::Bytes, proof_b: soroban_sdk::Bytes, proof_c: soroban_sdk::Bytes, public_inputs: Vec<BytesN<32>>, expires_at: u64, )` | `Result<bool, CredentialError>` |
| `bind_credential( env: Env, caller: Address, credential_id: BytesN<32>, )` | `Result<(), RecoveryError>` |
| `unbind_credential( env: Env, caller: Address, credential_id: BytesN<32>, )` | `Result<(), RecoveryError>` |
| `get_bound_credentials(env: Env, holder: Address)` | `Vec<BytesN<32>>` |
| `is_credential_bound(env: Env, holder: Address, credential_id: BytesN<32>)` | `bool` |
| `revoke(env: Env, issuer: Address, index: u64)` | — |
| `is_revoked(env: Env, issuer: Address, index: u64)` | `bool` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/identity.md`](../../docs/api/identity.md)
