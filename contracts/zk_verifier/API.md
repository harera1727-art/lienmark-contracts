# zk_verifier public interface

Verifies BN254 Groth16 zero-knowledge proofs and manages verification keys.

This file lists the public functions found in `contracts/zk_verifier/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | — |
| `propose_admin( env: Env, current_admin: Address, new_admin: Address, )` | `Result<(), ContractError>` |
| `accept_admin(env: Env, new_admin: Address)` | `Result<(), ContractError>` |
| `cancel_admin_transfer(env: Env, current_admin: Address)` | `Result<(), ContractError>` |
| `get_pending_admin(env: Env)` | `Option<Address>` |
| `set_rate_limit_config( env: Env, caller: Address, max_requests_per_window: u64, window_duration_seconds: u64, )` | `Result<(), ContractError>` |
| `set_verification_key( env: Env, caller: Address, vk: VerificationKey, )` | `Result<(), ContractError>` |
| `get_verification_key(env: Env)` | `Option<VerificationKey>` |
| `get_rate_limit_config(env: Env)` | `Option<(u64, u64)>` |
| `set_whitelist_enabled( env: Env, caller: Address, enabled: bool, )` | `Result<(), ContractError>` |
| `add_to_whitelist(env: Env, caller: Address, user: Address)` | `Result<(), ContractError>` |
| `remove_from_whitelist( env: Env, caller: Address, user: Address, )` | `Result<(), ContractError>` |
| `is_whitelist_enabled(env: Env)` | `bool` |
| `is_whitelisted(env: Env, user: Address)` | `bool` |
| `pause(env: Env, caller: Address)` | `Result<(), ContractError>` |
| `unpause(env: Env, caller: Address)` | `Result<(), ContractError>` |
| `is_paused(env: Env)` | `bool` |
| `verify_access(env: Env, request: AccessRequest)` | `Result<bool, ContractError>` |
| `verify_offchain_proof( env: Env, payload: OffChainVerificationPayload, )` | `Result<bool, ContractError>` |
| `set_trusted_verifier( env: Env, caller: Address, verifier_pubkey: BytesN<32>, enabled: bool, )` | `Result<(), ContractError>` |
| `is_trusted_verifier(env: Env, verifier_pubkey: BytesN<32>)` | `bool` |
| `get_nonce(env: Env, user: Address)` | `u64` |
| `verify_auth_level_access( env: Env, request: AccessRequest, required_auth_level: u32, )` | `Result<bool, ContractError>` |
| `verify_access_plonk(_env: Env, _request: AccessRequest)` | `Result<bool, ContractError>` |
| `verify_data_inclusion( env: Env, root: BytesN<32>, leaf: BytesN<32>, proof_path: Vec<(BytesN<32>, bool)>, )` | `bool` |
| `get_audit_record( env: Env, user: Address, resource_id: BytesN<32>, )` | `Option<AuditRecord>` |
| `verify_audit_chain(env: Env, user: Address, resource_id: BytesN<32>)` | `bool` |

## Error types

### `ContractError`

```text
Unauthorized = 1
RateLimited = 2
InvalidConfig = 3
EmptyPublicInputs = 4
TooManyPublicInputs = 5
DegenerateProof = 6
OversizedProofComponent = 7
MalformedG1Point = 8
```

## Related documents

- [`README.md`](README.md)
- [`docs/api/zk_verifier.md`](../../docs/api/zk_verifier.md)
