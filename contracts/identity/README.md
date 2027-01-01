# identity

Manages DIDs, verifiable credentials, delegates, and social recovery.

## Location

- Package: `identity`
- Manifest: `contracts/identity/Cargo.toml`
- Source: `contracts/identity/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/identity.md`](../../docs/api/identity.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 42 |

The interface has 42 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p identity --target wasm32-unknown-unknown --release
cargo test -p identity
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
