# orchestrator Contract API Reference

## Contract Purpose

Coordinates multi-step workflows and transactions with rollback and deadlock detection.

## Public Functions

The interface below is taken from `contracts/orchestrator/src`.

### `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, timeout_config: Option<TransactionTimeoutConfig>, )` | `Result<(), TransactionError>` |
| `start_transaction( env: Env, initiator: Address, operations: Vec<TransactionOperation>, timeout_seconds: Option<u64>, metadata: Vec<String>, )` | `Result<u64, TransactionError>` |
| `get_transaction( env: Env, transaction_id: u64, )` | `Result<TransactionLog, TransactionError>` |
| `get_active_transactions(env: Env)` | `Result<Vec<u64>, TransactionError>` |
| `rollback_transaction( env: Env, admin: Address, transaction_id: u64, )` | `Result<(), TransactionError>` |
| `process_timeouts(env: Env)` | `Result<Vec<u64>, TransactionError>` |
| `update_timeout_config( env: Env, admin: Address, config: TransactionTimeoutConfig, )` | `Result<(), TransactionError>` |
| `get_timeout_config(env: Env)` | `Result<TransactionTimeoutConfig, TransactionError>` |
| `set_workflow_governance( env: Env, admin: Address, governance: Address, )` | `Result<(), TransactionError>` |
| `create_workflow_template( env: Env, governance: Address, id: String, name: String, steps: Vec<WorkflowStep>, )` | `Result<u32, TransactionError>` |
| `deploy_workflow_template( env: Env, governance: Address, id: String, version: u32, )` | `Result<(), TransactionError>` |
| `get_workflow_template( env: Env, id: String, version: u32, )` | `Result<WorkflowTemplate, TransactionError>` |
| `get_deployed_workflow_version(env: Env, id: String)` | `Result<u32, TransactionError>` |

## Source

- [`contracts/orchestrator/README.md`](../../contracts/orchestrator/README.md)
- [`contracts/orchestrator/API.md`](../../contracts/orchestrator/API.md)
