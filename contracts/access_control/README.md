# access_control

Manages roles, permissions, attributes, and the admin allow-list for the contract suite.

## Location

- Package: `access_control`
- Manifest: `contracts/access_control/Cargo.toml`
- Source: `contracts/access_control/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/access_control.md`](../../docs/api/access_control.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 39 |

The interface has 39 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p access_control --target wasm32-unknown-unknown --release
cargo test -p access_control
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
