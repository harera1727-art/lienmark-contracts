# timelock

Queues governance transactions with delays, guardian veto, and grace-period expiry.

## Location

- Package: `timelock`
- Manifest: `contracts/timelock/Cargo.toml`
- Source: `contracts/timelock/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 16 |

The interface has 16 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p timelock --target wasm32-unknown-unknown --release
cargo test -p timelock
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
