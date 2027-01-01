# vault

Stores per-owner recovery vaults with guardians, key rotation, deadman release, and multi-asset balances.

## Location

- Package: `vault`
- Manifest: `contracts/vault/Cargo.toml`
- Source: `contracts/vault/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/vault.md`](../../docs/api/vault.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 28 |

The interface has 28 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p vault --target wasm32-unknown-unknown --release
cargo test -p vault
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
