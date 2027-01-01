# compliance

Enforces HIPAA, GDPR, BAA, and retention rules for healthcare data.

## Location

- Package: `compliance`
- Manifest: `contracts/compliance/Cargo.toml`
- Source: `contracts/compliance/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/compliance.md`](../../docs/api/compliance.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/access_control.rs` | 5 |
| `src/audit.rs` | 16 |
| `src/baa.rs` | 1 |
| `src/breach_detector.rs` | 7 |
| `src/gdpr.rs` | 9 |
| `src/hipaa.rs` | 1 |
| `src/retention.rs` | 3 |
| `src/rules_engine.rs` | 6 |

The interface has 48 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p compliance --target wasm32-unknown-unknown --release
cargo test -p compliance
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
