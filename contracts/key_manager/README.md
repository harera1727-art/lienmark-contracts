# key_manager

Derives, rotates, and recovers hierarchical keys with policy enforcement and audit trails.

## Location

- Package: `key_manager`
- Manifest: `contracts/key_manager/Cargo.toml`
- Source: `contracts/key_manager/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 25 |

The interface has 25 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p key_manager --target wasm32-unknown-unknown --release
cargo test -p key_manager
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
