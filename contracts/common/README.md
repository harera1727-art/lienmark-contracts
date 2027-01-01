# common

Shared Rust library with common errors, storage helpers, auth, multisig, rate limits, migration, and utility types.

## Location

- Package: `common`
- Manifest: `contracts/common/Cargo.toml`
- Source: `contracts/common/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/admin_tiers.rs` | 13 |
| `src/concurrency.rs` | 11 |
| `src/conflict_resolver.rs` | 1 |
| `src/consent.rs` | 13 |
| `src/hardening_592_595_601_602.rs` | 3 |
| `src/keys.rs` | 15 |
| `src/lib.rs` | 1 |
| `src/lineage.rs` | 15 |
| `src/meta_tx.rs` | 2 |
| `src/metering.rs` | 4 |
| `src/migration.rs` | 13 |
| `src/multisig.rs` | 9 |
| `src/nonce.rs` | 3 |
| `src/operational_transform.rs` | 3 |
| `src/pausable.rs` | 5 |
| `src/policy_dsl.rs` | 5 |
| `src/policy_engine.rs` | 11 |
| `src/progressive_auth.rs` | 9 |
| `src/provenance_graph.rs` | 8 |
| `src/rate_limit.rs` | 4 |
| `src/reentrancy_guard.rs` | 1 |
| `src/risk_engine.rs` | 3 |
| `src/session.rs` | 10 |
| `src/state_machine.rs` | 5 |
| `src/transaction.rs` | 6 |
| `src/ttl.rs` | 1 |
| `src/upgrade.rs` | 1 |
| `src/vector_clock.rs` | 6 |
| `src/versioned_storage.rs` | 5 |
| `src/whitelist.rs` | 6 |

The interface has 192 public functions. See [`API.md`](API.md) for the full list with signatures.

`common` is a shared Rust library. It is linked by other contracts and is not deployed as a standalone Wasm contract.

## Build and test

```bash
cargo build -p common --target wasm32-unknown-unknown --release
cargo test -p common
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
