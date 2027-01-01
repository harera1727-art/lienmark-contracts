# clinical_records

Stores and manages clinical record lifecycles, consent, and access grants.

## Location

- Package: `clinical_records`
- Manifest: `contracts/clinical_records/Cargo.toml`
- Source: `contracts/clinical_records/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/clinical_records.md`](../../docs/api/clinical_records.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 32 |

The interface has 32 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p clinical_records --target wasm32-unknown-unknown --release
cargo test -p clinical_records
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
