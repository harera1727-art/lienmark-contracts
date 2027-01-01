# audit

Stores tamper-evident audit log segments and entries with hash-chain verification.

## Location

- Package: `audit`
- Manifest: `contracts/audit/Cargo.toml`
- Source: `contracts/audit/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/audit.md`](../../docs/api/audit.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/contract.rs` | 18 |

The interface has 18 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p audit --target wasm32-unknown-unknown --release
cargo test -p audit
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
