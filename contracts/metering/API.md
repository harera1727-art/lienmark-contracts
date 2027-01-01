# metering public interface

Tracks per-tenant resource usage and enforces quotas and rate limits.

This file lists the public functions found in `contracts/metering/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), MeteringError>` |
| `get_admin(env: Env)` | `Result<Address, MeteringError>` |
| `set_gas_costs(env: Env, caller: Address, costs: GasCosts)` | `Result<(), MeteringError>` |
| `get_gas_costs(env: Env)` | `GasCosts` |
| `register_tenant( env: Env, caller: Address, tenant: Address, level: TenantLevel, parent: Address, )` | `Result<(), MeteringError>` |
| `deactivate_tenant( env: Env, caller: Address, tenant: Address, )` | `Result<(), MeteringError>` |
| `get_tenant(env: Env, tenant: Address)` | `Result<Tenant, MeteringError>` |
| `set_quota( env: Env, caller: Address, tenant: Address, quota: TenantQuota, )` | `Result<(), MeteringError>` |
| `remove_quota(env: Env, caller: Address, tenant: Address)` | `Result<(), MeteringError>` |
| `set_plan( env: Env, caller: Address, plan_id: u32, plan: plans::Plan, )` | `Result<(), MeteringError>` |
| `get_plan(env: Env, plan_id: u32)` | `Option<plans::Plan>` |
| `assign_plan( env: Env, caller: Address, tenant: Address, plan_id: u32, )` | `Result<(), MeteringError>` |
| `get_tenant_plan(env: Env, tenant: Address)` | `Option<u32>` |
| `get_quota(env: Env, tenant: Address)` | `Option<TenantQuota>` |
| `get_usage(env: Env, tenant: Address)` | `QuotaUsage` |
| `set_history_cap(env: Env, caller: Address, cap: u32)` | `Result<(), MeteringError>` |
| `get_usage_history( env: Env, tenant: Address, limit: Option<u32>, before: Option<u64>, )` | `Result<UsageHistoryPage, MeteringError>` |
| `record_gas( env: Env, caller: Address, tenant: Address, op_type: OperationType, )` | `Result<(), MeteringError>` |
| `open_billing_cycle(env: Env, caller: Address)` | `Result<u64, MeteringError>` |
| `close_billing_cycle(env: Env, caller: Address)` | `Result<BillingReport, MeteringError>` |
| `current_cycle_id(env: Env)` | `u64` |
| `get_billing_cycle(env: Env, cycle_id: u64)` | `Option<billing::BillingCycle>` |
| `set_billing_model( env: Env, caller: Address, tenant: Address, model: BillingModel, )` | `Result<(), MeteringError>` |
| `get_billing_model(env: Env, tenant: Address)` | `BillingModel` |
| `get_invoice(env: Env, tenant: Address, cycle_id: u64)` | `Option<Invoice>` |
| `settle_invoice(env: Env, caller: Address, cycle_id: u64)` | `Result<(), MeteringError>` |
| `mint_gas_tokens( env: Env, caller: Address, tenant: Address, amount: u64, )` | `Result<(), MeteringError>` |
| `gas_token_balance(env: Env, tenant: Address)` | `u64` |
| `freeze_gas_token_account( env: Env, caller: Address, tenant: Address, )` | `Result<(), MeteringError>` |
| `unfreeze_gas_token_account( env: Env, caller: Address, tenant: Address, )` | `Result<(), MeteringError>` |
| `get_gas_token_account(env: Env, tenant: Address)` | `gas_token::GasTokenAccount` |
| `total_gas_token_supply(env: Env)` | `u64` |
| `list_tenants_page(env: Env, start: u32, limit: u32)` | `Vec<Address>` |
| `list_tenants(env: Env)` | `Vec<Address>` |

## Error types

### `MeteringError`

```text
NotInitialized = 1
AlreadyInitialized = 2
Unauthorized = 3
TenantNotFound = 4
TenantAlreadyExists = 5
TenantInactive = 6
QuotaExceeded = 7
InvalidInput = 8
CycleAlreadyOpen = 9
NoCycleOpen = 10
InvoiceNotFound = 11
AlreadySettled = 12
InsufficientPrepaidBalance = 13
GasTokenAccountFrozen = 14
GasTokenInsufficientBalance = 15
ZeroMintAmount = 16
PlanNotFound = 17
```

## Related documents

- [`README.md`](README.md)
- [`docs/api/metering.md`](../../docs/api/metering.md)
