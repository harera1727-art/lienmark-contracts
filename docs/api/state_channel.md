# state_channel Contract API Reference

## Contract Purpose

Runs off-chain state channels with settlement, dispute windows, fraud proofs, and HTLCs.

## Public Functions

The interface below is taken from `contracts/state_channel/src`.

### `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, vision_records: Address, )` | `Result<(), CommonError>` |
| `set_dispute_window( env: Env, admin: Address, window_secs: u64, )` | `Result<(), CommonError>` |
| `get_dispute_window(env: Env)` | `u64` |
| `open_channel( env: Env, patient: Address, provider: Address, capacity: u64, patient_key: BytesN<32>, provider_key: BytesN<32>, )` | `Result<u64, CommonError>` |
| `signing_message(env: Env, channel_id: u64, op: u8, value: u64, nonce: u64)` | `Bytes` |
| `open_channel_with_timeout( env: Env, patient: Address, provider: Address, capacity: u64, dispute_window: u64, patient_key: BytesN<32>, provider_key: BytesN<32>, )` | `Result<u64, CommonError>` |
| `cooperative_close( env: Env, channel_id: u64, latest_balance: u64, latest_nonce: u64, patient_sig: soroban_sdk::BytesN<64>, provider_sig: soroban_sdk::BytesN<64>, )` | `Result<(), CommonError>` |
| `unilateral_close(env: Env, channel_id: u64, closer: Address)` | `Result<(), CommonError>` |
| `submit_fraud_proof( env: Env, channel_id: u64, invalid_state_nonce: u64, invalid_state_balance: u64, signature: soroban_sdk::BytesN<64>, )` | `Result<(), CommonError>` |
| `commit_records( env: Env, channel_id: u64, root: soroban_sdk::BytesN<32>, count: u32, )` | `Result<(), CommonError>` |
| `get_records_commitment( env: Env, channel_id: u64, )` | `Option<settlement::RecordCommitment>` |
| `compute_records_root( env: Env, records: soroban_sdk::Vec<settlement::BatchRecordInput>, )` | `Option<soroban_sdk::BytesN<32>>` |
| `settle( env: Env, channel_id: u64, records: soroban_sdk::Vec<settlement::BatchRecordInput>, )` | `Result<soroban_sdk::Vec<u64>, CommonError>` |
| `get_settled_records(env: Env, channel_id: u64)` | `soroban_sdk::Vec<u64>` |
| `rebalance( env: Env, channel_id: u64, new_capacity: u64, patient_sig: soroban_sdk::BytesN<64>, provider_sig: soroban_sdk::BytesN<64>, )` | `Result<(), CommonError>` |
| `get_fraud_penalty(env: Env, channel_id: u64)` | `u64` |
| `open_multi_hop( env: Env, patient: Address, provider: Address, intermediary: Address, capacity: u64, patient_key: BytesN<32>, provider_key: BytesN<32>, )` | `Result<u64, CommonError>` |
| `lock_htlc( env: Env, channel_id: u64, amount: u64, hash_lock: BytesN<32>, timelock: u64, )` | `Result<(), CommonError>` |
| `settle_two_hop( env: Env, in_channel_id: u64, out_channel_id: u64, hash_lock: BytesN<32>, preimage: Bytes, )` | `Result<(), CommonError>` |
| `refund_htlc( env: Env, channel_id: u64, hash_lock: BytesN<32>, )` | `Result<(), CommonError>` |
| `get_htlc(env: Env, channel_id: u64, hash_lock: BytesN<32>)` | `Option<channel::Htlc>` |
| `get_channel(env: Env, channel_id: u64)` | `Option<channel::Channel>` |
| `get_locked_amount(env: Env, channel_id: u64)` | `u64` |

## Source

- [`contracts/state_channel/README.md`](../../contracts/state_channel/README.md)
- [`contracts/state_channel/API.md`](../../contracts/state_channel/API.md)
