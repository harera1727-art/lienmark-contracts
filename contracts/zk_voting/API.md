# zk_voting public interface

Runs privacy-preserving voting with zero-knowledge proof verification.

This file lists the public functions found in `contracts/zk_voting/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address, option_count: u32)` | — |
| `create_ballot( env: Env, admin: Address, option_count: u32, open_time: u64, close_time: u64, )` | `Result<BallotId, VoteError>` |
| `get_ballot(env: Env, ballot_id: BallotId)` | `Result<BallotMeta, VoteError>` |
| `set_ballot_merkle_root( env: Env, ballot_id: BallotId, caller: Address, root: BytesN<32>, )` | `Result<(), VoteError>` |
| `set_ballot_verification_key( env: Env, ballot_id: BallotId, caller: Address, vk: VerificationKey, )` | `Result<(), VoteError>` |
| `get_ballot_verification_key(env: Env, ballot_id: BallotId)` | `Option<VerificationKey>` |
| `close_ballot_by_id( env: Env, ballot_id: BallotId, caller: Address, )` | `Result<(), VoteError>` |
| `cast_vote_on_ballot( env: Env, ballot_id: BallotId, nullifier: BytesN<32>, option_index: OptionIndex, proof: Proof, public_inputs: Vec<BytesN<32>>, )` | `Result<(), VoteError>` |
| `get_ballot_results(env: Env, ballot_id: BallotId)` | `Result<BallotResults, VoteError>` |
| `is_ballot_nullifier_used(env: Env, ballot_id: BallotId, nullifier: BytesN<32>)` | `bool` |
| `get_ballot_merkle_root(env: Env, ballot_id: BallotId)` | `Option<BytesN<32>>` |
| `set_merkle_root(env: Env, caller: Address, root: BytesN<32>)` | — |
| `set_verification_key(env: Env, caller: Address, vk: VerificationKey)` | — |
| `get_verification_key(env: Env)` | `Option<VerificationKey>` |
| `close_ballot(env: Env, caller: Address)` | — |
| `cast_vote( env: Env, nullifier: BytesN<32>, option_index: OptionIndex, proof: Proof, public_inputs: Vec<BytesN<32>>, )` | `Result<(), VoteError>` |
| `get_results(env: Env)` | `BallotResults` |
| `is_nullifier_used(env: Env, nullifier: BytesN<32>)` | `bool` |
| `get_merkle_root(env: Env)` | `Option<BytesN<32>>` |

## Error types

### `VoteError`

```text
BallotNotOpen = 1
InvalidProof = 2
NullifierAlreadyUsed = 3
InvalidOption = 4
Unauthorized = 5
MerkleRootNotSet = 6
BallotNotFound = 7
InvalidTimeWindow = 8
```

## Related documents

- [`README.md`](README.md)
- [`docs/api/zk_voting.md`](../../docs/api/zk_voting.md)
