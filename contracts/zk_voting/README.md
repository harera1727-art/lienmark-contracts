# zk_voting

Runs privacy-preserving voting with zero-knowledge proof verification.

## Location

- Package: `zk_voting`
- Manifest: `contracts/zk_voting/Cargo.toml`
- Source: `contracts/zk_voting/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/zk_voting.md`](../../docs/api/zk_voting.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 19 |

The interface has 19 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p zk_voting --target wasm32-unknown-unknown --release
cargo test -p zk_voting
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
