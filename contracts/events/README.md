# events

Publishes, indexes, and replays contract events with schemas, subscriptions, and consumer groups.

## Location

- Package: `events`
- Manifest: `contracts/events/Cargo.toml`
- Source: `contracts/events/src/`
- Interface reference: [`API.md`](API.md)

## Source layout

| Source file | Public functions |
|---|---|
| `src/lib.rs` | 30 |

The interface has 30 public functions. See [`API.md`](API.md) for the full list with signatures.

## Build and test

```bash
cargo build -p events --target wasm32-unknown-unknown --release
cargo test -p events
```

## Related documents

- [Contracts index](../README.md)
- [Repository README](../../README.md)
- [Error codes](../../docs/error-codes.md)
- [Testing guide](../../docs/testing.md)
