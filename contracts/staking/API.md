# staking public interface

Manages token staking, reward accumulation, and timelocked withdrawals.

This file lists the public functions found in `contracts/staking/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, stake_token: Address, reward_token: Address, reward_rate: i128, lock_period: u64, )` | `Result<(), ContractError>` |
| `stake(env: Env, staker: Address, amount: i128)` | `Result<(), ContractError>` |
| `stake_with_tolerance( env: Env, staker: Address, amount: i128, min_share_bps: i128, )` | `Result<(), ContractError>` |
| `request_unstake(env: Env, staker: Address, amount: i128)` | `Result<u64, ContractError>` |
| `withdraw(env: Env, staker: Address, request_id: u64)` | `Result<(), ContractError>` |
| `claim_rewards(env: Env, staker: Address)` | `Result<i128, ContractError>` |
| `get_staked(env: Env, staker: Address)` | `i128` |
| `get_pending_rewards(env: Env, staker: Address)` | `i128` |
| `get_staker_info(env: Env, staker: Address)` | `StakerInfo` |
| `get_reward_rate(env: Env)` | `i128` |
| `get_total_staked(env: Env)` | `i128` |
| `get_lock_period(env: Env)` | `u64` |
| `get_rate_change_delay(env: Env)` | `u64` |
| `get_pending_rate_change(env: Env)` | `Result<RateChangeProposal, ContractError>` |
| `get_unstake_request(env: Env, request_id: u64)` | `Result<UnstakeRequest, ContractError>` |
| `get_stake_since(env: Env, staker: Address)` | `u64` |
| `get_stake_age(env: Env, staker: Address)` | `u64` |
| `is_initialized(env: Env)` | `bool` |
| `get_admin(env: Env)` | `Result<Address, ContractError>` |
| `propose_admin( env: Env, current_admin: Address, new_admin: Address, )` | `Result<(), ContractError>` |
| `accept_admin(env: Env, new_admin: Address)` | `Result<(), ContractError>` |
| `cancel_admin_transfer(env: Env, current_admin: Address)` | `Result<(), ContractError>` |
| `get_pending_admin(env: Env)` | `Option<Address>` |
| `configure_multisig( env: Env, caller: Address, signers: soroban_sdk::Vec<Address>, threshold: u32, )` | `Result<(), ContractError>` |
| `propose_admin_action( env: Env, proposer: Address, action: Symbol, data_hash: BytesN<32>, )` | `Result<u64, ContractError>` |
| `approve_admin_action( env: Env, approver: Address, proposal_id: u64, )` | `Result<(), ContractError>` |
| `get_multisig_config(env: Env)` | `Option<multisig::MultisigConfig>` |
| `get_proposal(env: Env, proposal_id: u64)` | `Option<multisig::Proposal>` |
| `set_reward_rate( env: Env, caller: Address, new_rate: i128, proposal_id: u64, )` | `Result<(), ContractError>` |
| `apply_reward_rate(env: Env, caller: Address)` | `Result<(), ContractError>` |
| `set_rate_change_delay( env: Env, caller: Address, delay: u64, )` | `Result<(), ContractError>` |
| `set_lock_period( env: Env, caller: Address, new_period: u64, proposal_id: u64, )` | `Result<(), ContractError>` |
| `promote_admin( env: Env, caller: Address, target: Address, tier: AdminTier, )` | `Result<(), ContractError>` |
| `demote_admin(env: Env, caller: Address, target: Address)` | `Result<(), ContractError>` |
| `get_admin_tier(env: Env, admin: Address)` | `Option<AdminTier>` |
| `pause(env: Env, caller: Address)` | `Result<(), ContractError>` |
| `unpause(env: Env, caller: Address)` | `Result<(), ContractError>` |
| `is_paused(env: Env)` | `bool` |
| `slash( env: Env, caller: Address, validator: Address, amount: i128, )` | `Result<i128, ContractError>` |
| `submit_evidence( env: Env, reporter: Address, validator: Address, evidence_hash: BytesN<32>, requested_amount: i128, bond: i128, )` | `Result<u64, ContractError>` |
| `confirm_evidence( env: Env, caller: Address, evidence_id: u64, )` | `Result<u64, ContractError>` |
| `reject_evidence( env: Env, caller: Address, evidence_id: u64, )` | `Result<(), ContractError>` |
| `get_evidence(env: Env, evidence_id: u64)` | `Result<SlashEvidence, ContractError>` |
| `file_appeal( env: Env, validator: Address, slash_id: u64, requested_amount: i128, )` | `Result<u64, ContractError>` |
| `resolve_appeal( env: Env, caller: Address, appeal_id: u64, approved_amount: i128, )` | `Result<(), ContractError>` |
| `get_slash_record(env: Env, slash_id: u64)` | `Result<SlashRecord, ContractError>` |
| `get_appeal(env: Env, appeal_id: u64)` | `Result<SlashAppeal, ContractError>` |
| `register_provider( env: Env, provider: Address, commission_bps: u32, )` | `Result<(), ContractError>` |
| `delegate( env: Env, delegator: Address, provider: Address, amount: i128, )` | `Result<(), ContractError>` |
| `undelegate(env: Env, delegator: Address, amount: i128)` | `Result<(), ContractError>` |
| `get_delegation(env: Env, delegator: Address)` | `Option<Delegation>` |
| `get_provider_commission(env: Env, provider: Address)` | `Option<u32>` |
| `get_delegated_total(env: Env, provider: Address)` | `i128` |
| `prepare_stake(env: Env, staker: Address, amount: i128)` | `Result<(), ContractError>` |
| `commit_stake(env: Env, staker: Address, amount: i128)` | `Result<(), ContractError>` |
| `rollback_stake(env: Env, staker: Address, _amount: i128)` | `Result<(), ContractError>` |
| `prepare_request_unstake( env: Env, staker: Address, amount: i128, )` | `Result<(), ContractError>` |
| `commit_request_unstake( env: Env, staker: Address, amount: i128, )` | `Result<u64, ContractError>` |
| `rollback_request_unstake( env: Env, staker: Address, _amount: i128, )` | `Result<(), ContractError>` |
| `prepare_withdraw( env: Env, staker: Address, request_id: u64, )` | `Result<(), ContractError>` |
| `commit_withdraw( env: Env, staker: Address, request_id: u64, )` | `Result<(), ContractError>` |
| `rollback_withdraw( env: Env, staker: Address, request_id: u64, )` | `Result<(), ContractError>` |
| `prepare_claim_rewards(env: Env, staker: Address)` | `Result<(), ContractError>` |
| `commit_claim_rewards(env: Env, staker: Address)` | `Result<i128, ContractError>` |
| `rollback_claim_rewards(env: Env, staker: Address)` | `Result<(), ContractError>` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/staking.md`](../../docs/api/staking.md)
