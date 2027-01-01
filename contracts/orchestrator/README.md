# orchestrator

Coordinates multi-step workflows and transactions with rollback and deadlock detection.

## Location

- Package: `orchestrator`
- Manifest: `contracts/orchestrator/Cargo.toml`
- Source: `contracts/orchestrator/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 13 |

The interface has 13 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p orchestrator --target wasm32-unknown-unknown --release
cargo test -p orchestrator
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
