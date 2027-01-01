# treasury public interface

Manages DAO fund allocation and spending with multisig approval.

This file lists the public functions found in `contracts/treasury/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, signers: Vec<Address>, threshold: u32, )` | `Result<(), ContractError>` |
| `pause(env: Env, admin: Address)` | `Result<(), ContractError>` |
| `unpause(env: Env, admin: Address)` | `Result<(), ContractError>` |
| `is_paused(env: Env)` | `bool` |
| `set_dex_router(env: Env, admin: Address, router: Address)` | `Result<(), ContractError>` |
| `set_asset_limit( env: Env, admin: Address, asset: Address, limit: i128, )` | `Result<(), ContractError>` |
| `get_config(env: Env)` | `Result<TreasuryConfig, ContractError>` |
| `get_limit(env: Env, asset: Address)` | `i128` |
| `set_category_limit( env: Env, admin: Address, category: Symbol, limit: i128, )` | `Result<(), ContractError>` |
| `get_category_limit(env: Env, category: Symbol)` | `i128` |
| `set_period_duration( env: Env, admin: Address, duration: u64, )` | `Result<(), ContractError>` |
| `get_period_duration(env: Env)` | `u64` |
| `set_governor(env: Env, caller: Address, governor: Address)` | `Result<(), ContractError>` |
| `get_governor(env: Env)` | `Option<Address>` |
| `governor_spend( env: Env, caller: Address, asset: Address, to: Address, amount: i128, category: Symbol, )` | `Result<(), ContractError>` |
| `create_transfer_proposal( env: Env, proposer: Address, asset: Address, to: Address, amount: i128, category: Symbol, description: String, expires_at: u64, )` | `Result<Proposal, ContractError>` |
| `create_swap_proposal( env: Env, proposer: Address, path: Vec<Address>, amount_in: i128, min_out: i128, category: Symbol, description: String, expires_at: u64, )` | `Result<Proposal, ContractError>` |
| `get_proposal(env: Env, id: u64)` | `Option<Proposal>` |
| `approve_proposal(env: Env, signer: Address, id: u64)` | `Result<(), ContractError>` |
| `execute_proposal(env: Env, signer: Address, id: u64)` | `Result<(), ContractError>` |
| `get_allocation_for_category( env: Env, asset: Address, category: Symbol, )` | `AllocationSummary` |
| `get_category_spent_in_period(env: Env, category: Symbol)` | `i128` |
| `create_stream( env: Env, caller: Address, recipient: Address, asset: Address, deposit: i128, start_time: u64, stop_time: u64, rate: i128, cliff: u64, )` | `Result<u64, ContractError>` |
| `claim(env: Env, recipient: Address, stream_id: u64)` | `Result<i128, ContractError>` |
| `cancel_stream(env: Env, caller: Address, stream_id: u64)` | `Result<(), ContractError>` |
| `get_stream(env: Env, stream_id: u64)` | `Option<Stream>` |
| `get_claimable_amount(env: Env, stream_id: u64)` | `Result<i128, ContractError>` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/treasury.md`](../../docs/api/treasury.md)
