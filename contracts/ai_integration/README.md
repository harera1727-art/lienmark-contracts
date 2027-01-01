# ai_integration

Registers AI providers, tracks analysis requests and results, records anomaly flags, and computes provider reputation.

## Location

- Package: `ai_integration`
- Manifest: `contracts/ai_integration/Cargo.toml`
- Source: `contracts/ai_integration/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 20 |

The interface has 20 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p ai_integration --target wasm32-unknown-unknown --release
cargo test -p ai_integration
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
