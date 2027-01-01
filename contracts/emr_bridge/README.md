# emr_bridge

Syncs records between external EMR systems and on-chain records.

## Location

- Package: `emr_bridge`
- Manifest: `contracts/emr_bridge/Cargo.toml`
- Source: `contracts/emr_bridge/src/`
- Interface reference: [`API.md`](API.md)
- Contract API reference: [`docs/api/emr_bridge.md`](../../docs/api/emr_bridge.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 19 |

The interface has 19 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p emr_bridge --target wasm32-unknown-unknown --release
cargo test -p emr_bridge
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
