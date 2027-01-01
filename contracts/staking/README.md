# staking

Manages token staking, reward accumulation, and timelocked withdrawals.

## Location

- Package: `staking`
- Manifest: `contracts/staking/Cargo.toml`
- Source: `contracts/staking/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/staking.md`](../../docs/api/staking.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 65 |

The interface has 65 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p staking --target wasm32-unknown-unknown --release
cargo test -p staking
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
