# metering

Tracks per-tenant resource usage and enforces quotas and rate limits.

## Location

- Package: `metering`
- Manifest: `contracts/metering/Cargo.toml`
- Source: `contracts/metering/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/metering.md`](../../docs/api/metering.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 34 |

The interface has 34 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p metering --target wasm32-unknown-unknown --release
cargo test -p metering
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
