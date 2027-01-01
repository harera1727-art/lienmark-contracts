# delegation Contract API Reference

## Contract Purpose

Creates delegated tasks, assigns executors, and verifies submitted results.

## Public Functions

The interface below is taken from `contracts/delegation/src`.

### `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), DelegationError>` |
| `submit_task( env: Env, creator: Address, input_data: BytesN<32>, priority: u32, deadline: u64, )` | `u64` |
| `register_executor(env: Env, executor: Address)` | — |
| `assign_task(env: Env, executor: Address, task_id: u64)` | `Result<(), DelegationError>` |
| `expire_task(env: Env, task_id: u64)` | `Result<(), DelegationError>` |
| `submit_result( env: Env, executor: Address, task_id: u64, result: BytesN<32>, proof: BytesN<32>, )` | `Result<(), DelegationError>` |
| `get_task(env: Env, task_id: u64)` | `Option<task_queue::Task>` |
| `get_executor_info(env: Env, executor: Address)` | `Option<executor::ExecutorInfo>` |
| `get_admin(env: Env)` | `Option<Address>` |

## Error Codes

### `DelegationError`

```text
AlreadyInitialized = 1
TaskNotFound = 2
ExecutorNotRegistered = 3
TaskNotPending = 4
TaskNotAssigned = 5
NotAssignedExecutor = 6
DeadlinePassed = 7
TaskNotOverdue = 8
TaskFinalized = 9
InvalidCompletion = 10
```

## Source

- [`contracts/delegation/README.md`](../../contracts/delegation/README.md)
- [`contracts/delegation/API.md`](../../contracts/delegation/API.md)
