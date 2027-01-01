# zk_verifier

Verifies BN254 Groth16 zero-knowledge proofs and manages verification keys.

## Location

- Package: `zk_verifier`
- Manifest: `contracts/zk_verifier/Cargo.toml`
- Source: `contracts/zk_verifier/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/zk_verifier.md`](../../docs/api/zk_verifier.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 27 |

The interface has 27 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p zk_verifier --target wasm32-unknown-unknown --release
cargo test -p zk_verifier
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
