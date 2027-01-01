# delegation

Creates delegated tasks, assigns executors, and verifies submitted results.

## Location

- Package: `retinax-delegation`
- Manifest: `contracts/delegation/Cargo.toml`
- Source: `contracts/delegation/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 9 |

The interface has 9 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p retinax-delegation --target wasm32-unknown-unknown --release
cargo test -p retinax-delegation
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
