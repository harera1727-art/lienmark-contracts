# governor public interface

Runs proposal creation, voting, quorum checks, and execution for DAO governance.

This file lists the public functions found in `contracts/governor/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, staking_contract: Address, treasury_contract: Address, total_vote_supply: i128, )` | `Result<(), ContractError>` |
| `create_proposal( env: Env, proposer: Address, proposal_type: ProposalType, title: String, actions: Vec<ProposalAction>, )` | `Result<u64, ContractError>` |
| `create_proposal_with_category( env: Env, proposer: Address, proposal_type: ProposalType, category: ProposalCategory, title: String, actions: Vec<ProposalAction>, )` | `Result<u64, ContractError>` |
| `advance_phase( env: Env, caller: Address, proposal_id: u64, )` | `Result<ProposalPhase, ContractError>` |
| `commit_vote( env: Env, voter: Address, proposal_id: u64, commitment: BytesN<32>, )` | `Result<(), ContractError>` |
| `commit_vote_as_delegate( env: Env, delegate: Address, voter: Address, proposal_id: u64, commitment: BytesN<32>, )` | `Result<(), ContractError>` |
| `reveal_vote( env: Env, voter: Address, proposal_id: u64, choice: VoteChoice, salt: BytesN<32>, )` | `Result<i128, ContractError>` |
| `delegate(env: Env, voter: Address, delegate: Address)` | `Result<(), ContractError>` |
| `revoke_delegation(env: Env, voter: Address)` | `Result<(), ContractError>` |
| `execute_proposal( env: Env, caller: Address, proposal_id: u64, )` | `Result<(), ContractError>` |
| `set_guardian(env: Env, caller: Address, guardian: Address)` | `Result<(), ContractError>` |
| `get_guardian(env: Env)` | `Option<Address>` |
| `veto(env: Env, caller: Address, proposal_id: u64)` | `Result<(), ContractError>` |
| `set_category_config( env: Env, caller: Address, category: ProposalCategory, quorum_bps: u32, pass_threshold_bps: u32, )` | `Result<(), ContractError>` |
| `get_category_config(env: Env, category: ProposalCategory)` | `CategoryConfig` |
| `set_total_vote_supply( env: Env, caller: Address, supply: i128, )` | `Result<(), ContractError>` |
| `set_voting_period(env: Env, caller: Address, secs: u64)` | `Result<(), ContractError>` |
| `get_voting_period(env: Env)` | `u64` |
| `get_proposal_vote_supply(env: Env, proposal_id: u64)` | `Option<i128>` |
| `get_proposal(env: Env, proposal_id: u64)` | `Option<Proposal>` |
| `get_proposal_summary(env: Env, proposal_id: u64)` | `Option<ProposalSummary>` |
| `get_delegation(env: Env, voter: Address)` | `Option<Delegation>` |
| `get_delegation_count(env: Env, delegate: Address)` | `u32` |
| `has_voted(env: Env, proposal_id: u64, voter: Address)` | `bool` |
| `has_committed(env: Env, proposal_id: u64, voter: Address)` | `bool` |
| `is_initialized(env: Env)` | `bool` |
| `get_admin(env: Env)` | `Result<Address, ContractError>` |
| `get_vote_power(env: Env, voter: Address)` | `Result<i128, ContractError>` |

## `src/mock_staking.rs`

| Function | Returns |
|---|---|
| `stake(env: Env, staker: Address, amount: i128)` | — |
| `pin_age(env: Env, staker: Address, age_secs: u64)` | — |
| `get_staked(env: Env, staker: Address)` | `i128` |
| `get_stake_age(env: Env, staker: Address)` | `u64` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/governor.md`](../../docs/api/governor.md)
