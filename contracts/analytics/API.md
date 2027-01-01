# analytics public interface

Computes privacy-preserving aggregate analytics over on-chain records.

This file lists the public functions found in `contracts/analytics/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, aggregator: Address, pub_key: PaillierPublicKey, priv_key: Option<PaillierPrivateKey>, )` | `Result<(), ContractError>` |
| `get_dep_ver(env: Env)` | `u32` |
| `set_aggregator(env: Env, new_aggregator: Address)` | `Result<(), ContractError>` |
| `set_paillier_keys( env: Env, pub_key: PaillierPublicKey, priv_key: Option<PaillierPrivateKey>, )` | `Result<(), ContractError>` |
| `get_dp_params(env: Env)` | `DpParams` |
| `set_dp_params(env: Env, epsilon: u32, sensitivity: i128)` | `Result<(), ContractError>` |
| `get_min_cohort(env: Env, kind: Symbol)` | `i128` |
| `set_min_cohort(env: Env, kind: Symbol, min_count: i128)` | `Result<(), ContractError>` |
| `get_admin(env: Env)` | `Address` |
| `get_aggregator(env: Env)` | `Address` |
| `import_metric_from_source( env: Env, caller: Address, source: Address, kind: Symbol, dims: MetricDimensions, )` | `Result<MetricValue, ContractError>` |
| `encrypt(env: Env, m: i128)` | `i128` |
| `add_ciphertexts(env: Env, c1: i128, c2: i128)` | `i128` |
| `decrypt(env: Env, caller: Address, c: i128)` | `Result<i128, ContractError>` |
| `aggregate_records( env: Env, caller: Address, kind: Symbol, dims: MetricDimensions, ciphertexts: Vec<i128>, )` | `Result<(), ContractError>` |
| `aggregate_records_in_window( env: Env, caller: Address, kind: Symbol, dims: MetricDimensions, ciphertexts: Vec<i128>, not_before: u64, expires_at: u64, )` | `Result<(), ContractError>` |
| `get_metric( env: Env, kind: Symbol, dims: MetricDimensions, )` | `Result<MetricValue, ContractError>` |
| `get_trend( env: Env, kind: Symbol, region: Option<Symbol>, age_band: Option<Symbol>, condition: Option<Symbol>, start_bucket: u64, end_bucket: u64, )` | `Result<Vec<TrendPoint>, ContractError>` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/analytics.md`](../../docs/api/analytics.md)
