# governor

Runs proposal creation, voting, quorum checks, and execution for DAO governance.

## Location

- Package: `governor`
- Manifest: `contracts/governor/Cargo.toml`
- Source: `contracts/governor/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/governor.md`](../../docs/api/governor.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 28 |
| `src/mock_staking.rs` | 4 |

The interface has 32 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p governor --target wasm32-unknown-unknown --release
cargo test -p governor
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
