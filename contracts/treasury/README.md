# treasury

Manages DAO fund allocation and spending with multisig approval.

## Location

- Package: `treasury`
- Manifest: `contracts/treasury/Cargo.toml`
- Source: `contracts/treasury/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/treasury.md`](../../docs/api/treasury.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 27 |

The interface has 27 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p treasury --target wasm32-unknown-unknown --release
cargo test -p treasury
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
