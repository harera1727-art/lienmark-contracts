# timelock Contract API Reference

## Contract Purpose

Queues governance transactions with delays, guardian veto, and grace-period expiry.

## Public Functions

The interface below is taken from `contracts/timelock/src`.

### `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address, min_delay: u64)` | `Result<(), TimelockError>` |
| `get_admin(env: Env)` | `Result<Address, TimelockError>` |
| `get_min_delay(env: Env)` | `Result<u64, TimelockError>` |
| `get_queue(env: Env)` | `Result<Vec<Tx>, TimelockError>` |
| `get_tx(env: Env, id: BytesN<32>)` | `Result<Tx, TimelockError>` |
| `queue_tx( env: Env, caller: Address, id: BytesN<32>, delay: u64, )` | `Result<u64, TimelockError>` |
| `prioritize_tx(env: Env, caller: Address, id: BytesN<32>)` | `Result<(), TimelockError>` |
| `execute_tx(env: Env, caller: Address, id: BytesN<32>)` | `Result<(), TimelockError>` |
| `get_grace_period(env: Env)` | `Result<u64, TimelockError>` |
| `set_grace_period(env: Env, caller: Address, grace: u64)` | `Result<(), TimelockError>` |
| `get_expiry(env: Env, id: BytesN<32>)` | `Result<u64, TimelockError>` |
| `expire_tx(env: Env, id: BytesN<32>)` | `Result<(), TimelockError>` |
| `set_guardian(env: Env, caller: Address, guardian: Address)` | `Result<(), TimelockError>` |
| `get_guardian(env: Env)` | `Result<Address, TimelockError>` |
| `cancel_tx(env: Env, caller: Address, id: BytesN<32>)` | `Result<(), TimelockError>` |
| `veto_tx(env: Env, caller: Address, id: BytesN<32>)` | `Result<(), TimelockError>` |

## Error Codes

### `TimelockError`

```text
AlreadyInitialized = 1
NotInitialized = 2
Unauthorized = 3
TxAlreadyQueued = 4
TxNotFound = 5
TooEarly = 6
DelayTooShort = 7
Expired = 8
NotExpired = 9
InvalidGracePeriod = 10
```

## Source

- [`contracts/timelock/README.md`](../../contracts/timelock/README.md)
- [`contracts/timelock/API.md`](../../contracts/timelock/API.md)
