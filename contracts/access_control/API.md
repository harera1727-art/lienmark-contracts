# access_control public interface

Manages roles, permissions, attributes, and the admin allow-list for the contract suite.

This file lists the public functions found in `contracts/access_control/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), AccessControlError>` |
| `upgrade( env: Env, caller: Address, new_wasm_hash: soroban_sdk::BytesN<32>, )` | `Result<(), AccessControlError>` |
| `get_admin(env: Env)` | `Option<Address>` |
| `propose_admin( env: Env, current_admin: Address, new_admin: Address, )` | `Result<(), AccessControlError>` |
| `accept_admin(env: Env, new_admin: Address)` | `Result<(), AccessControlError>` |
| `set_paused(env: Env, caller: Address, paused: bool)` | `Result<(), AccessControlError>` |
| `set_whitelist_enabled( env: Env, caller: Address, enabled: bool, )` | `Result<(), AccessControlError>` |
| `is_whitelist_enabled(env: Env)` | `bool` |
| `add_to_whitelist( env: Env, caller: Address, user: Address, )` | `Result<(), AccessControlError>` |
| `batch_add_to_whitelist( env: Env, caller: Address, users: Vec<Address>, )` | `Result<(), AccessControlError>` |
| `remove_from_whitelist( env: Env, caller: Address, user: Address, )` | `Result<(), AccessControlError>` |
| `batch_remove_from_whitelist( env: Env, caller: Address, users: Vec<Address>, )` | `Result<(), AccessControlError>` |
| `get_whitelisted_addresses(env: Env, offset: u32, limit: u32)` | `(Vec<Address>, u32)` |
| `check_whitelist(env: Env, user: Address)` | `bool` |
| `is_whitelisted(env: Env, user: Address)` | `bool` |
| `assign_role( env: Env, caller: Address, user: Address, role: Role, expires_at: u64, )` | `Result<(), AccessControlError>` |
| `revoke_role(env: Env, caller: Address, user: Address)` | `Result<(), AccessControlError>` |
| `get_role(env: Env, user: Address)` | `Role` |
| `set_role_parent( env: Env, caller: Address, role: Role, parent: Role, )` | `Result<(), AccessControlError>` |
| `clear_role_parent( env: Env, caller: Address, role: Role, )` | `Result<(), AccessControlError>` |
| `get_role_parent(env: Env, role: Role)` | `Option<Role>` |
| `has_permission(env: Env, user: Address, permission: Permission)` | `bool` |
| `has_delegated_permission( env: Env, delegator: Address, delegatee: Address, permission: Permission, )` | `bool` |
| `grant_custom_permission( env: Env, caller: Address, user: Address, permission: Permission, )` | `Result<(), AccessControlError>` |
| `revoke_custom_permission( env: Env, caller: Address, user: Address, permission: Permission, )` | `Result<(), AccessControlError>` |
| `set_max_delegation_depth( env: Env, caller: Address, max_depth: u32, )` | `Result<(), AccessControlError>` |
| `get_max_delegation_depth(env: Env)` | `u32` |
| `delegate_role( env: Env, delegator: Address, delegatee: Address, role: Role, expires_at: u64, )` | `Result<(), AccessControlError>` |
| `revoke_delegation( env: Env, delegator: Address, delegatee: Address, )` | `Result<(), AccessControlError>` |
| `delegate_permissions( env: Env, delegator: Address, delegatee: Address, permissions: Vec<Permission>, expires_at: u64, )` | `Result<(), AccessControlError>` |
| `revoke_scoped_delegation( env: Env, delegator: Address, delegatee: Address, )` | `Result<(), AccessControlError>` |
| `create_group( env: Env, caller: Address, group_name: Symbol, permissions: Vec<Permission>, )` | `Result<(), AccessControlError>` |
| `add_to_group( env: Env, caller: Address, user: Address, group_name: Symbol, )` | `Result<(), AccessControlError>` |
| `remove_from_group( env: Env, caller: Address, user: Address, group_name: Symbol, )` | `Result<(), AccessControlError>` |
| `get_user_groups(env: Env, user: Address)` | `Vec<Symbol>` |
| `create_access_policy( env: Env, caller: Address, policy_id: Symbol, name: Symbol, conditions: PolicyConditions, )` | `Result<(), AccessControlError>` |
| `set_user_credential( env: Env, caller: Address, user: Address, credential: CredentialType, )` | `Result<(), AccessControlError>` |
| `set_record_sensitivity( env: Env, caller: Address, record_id: u64, sensitivity: SensitivityLevel, )` | `Result<(), AccessControlError>` |
| `evaluate_access_policy( env: Env, policy_id: Symbol, user: Address, record_id: u64, current_time: u64, )` | `bool` |

## Error types

### `AccessControlError`

```text
Unauthorized = 1
InvalidInput = 2
NotFound = 3
DelegationExpired = 4
Paused = 5
AlreadyExists = 6
AlreadyInitialized = 7
DelegationDepthExceeded = 8
```

## Related documents

- [`README.md`](README.md)
- [`docs/api/access_control.md`](../../docs/api/access_control.md)
