# cross_chain

Validates cross-chain messages and proofs for asset and identity bridging.

## Location

- Package: `cross_chain`
- Manifest: `contracts/cross_chain/Cargo.toml`
- Source: `contracts/cross_chain/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/cross_chain.md`](../../docs/api/cross_chain.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 14 |

The interface has 14 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p cross_chain --target wasm32-unknown-unknown --release
cargo test -p cross_chain
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
