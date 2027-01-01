# analytics

Computes privacy-preserving aggregate analytics over on-chain records.

## Location

- Package: `analytics`
- Manifest: `contracts/analytics/Cargo.toml`
- Source: `contracts/analytics/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/analytics.md`](../../docs/api/analytics.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 18 |

The interface has 18 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p analytics --target wasm32-unknown-unknown --release
cargo test -p analytics
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
