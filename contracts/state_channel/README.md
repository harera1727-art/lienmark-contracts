# state_channel

Runs off-chain state channels with settlement, dispute windows, fraud proofs, and HTLCs.

## Location

- Package: `retinax-state-channel`
- Manifest: `contracts/state_channel/Cargo.toml`
- Source: `contracts/state_channel/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 23 |

The interface has 23 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p retinax-state-channel --target wasm32-unknown-unknown --release
cargo test -p retinax-state-channel
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
