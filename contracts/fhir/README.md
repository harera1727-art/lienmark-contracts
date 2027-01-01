# fhir

Registers and validates FHIR resources on-chain.

## Location

- Package: `fhir`
- Manifest: `contracts/fhir/Cargo.toml`
- Source: `contracts/fhir/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/fhir.md`](../../docs/api/fhir.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 17 |

The interface has 17 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p fhir --target wasm32-unknown-unknown --release
cargo test -p fhir
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
