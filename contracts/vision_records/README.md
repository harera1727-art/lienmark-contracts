# vision_records

Manages eye-care records, appointments, prescriptions, insurance, audit, retention, and access control.

## Location

- Package: `vision_records`
- Manifest: `contracts/vision_records/Cargo.toml`
- Source: `contracts/vision_records/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/access_grants.rs` | 22 |
| `src/admin.rs` | 23 |
| `src/archive.rs` | 5 |
| `src/lib.rs` | 2 |
| `src/multisig.rs` | 5 |
| `src/permissions.rs` | 17 |
| `src/prescriptions.rs` | 4 |
| `src/profile.rs` | 8 |
| `src/provenance.rs` | 8 |
| `src/provider_registry.rs` | 7 |
| `src/records.rs` | 24 |
| `src/transactions.rs` | 9 |
| `src/user.rs` | 2 |

The interface has 136 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p vision_records --target wasm32-unknown-unknown --release
cargo test -p vision_records
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
