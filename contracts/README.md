# Contracts

This directory contains the Soroban smart contracts and the shared `common` library.

## Contract catalog

| Contract | Package | Public functions | Documentation |
|---|---|---|---|
| [`access_control`](access_control/README.md) | `access_control` | 39 | [`API.md`](access_control/API.md) |
| [`ai_integration`](ai_integration/README.md) | `ai_integration` | 20 | [`API.md`](ai_integration/API.md) |
| [`analytics`](analytics/README.md) | `analytics` | 18 | [`API.md`](analytics/API.md) |
| [`audit`](audit/README.md) | `audit` | 18 | [`API.md`](audit/API.md) |
| [`clinical_records`](clinical_records/README.md) | `clinical_records` | 32 | [`API.md`](clinical_records/API.md) |
| [`common`](common/README.md) | `common` | 192 | [`API.md`](common/API.md) |
| [`compliance`](compliance/README.md) | `compliance` | 48 | [`API.md`](compliance/API.md) |
| [`cross_chain`](cross_chain/README.md) | `cross_chain` | 14 | [`API.md`](cross_chain/API.md) |
| [`delegation`](delegation/README.md) | `retinax-delegation` | 9 | [`API.md`](delegation/API.md) |
| [`emr_bridge`](emr_bridge/README.md) | `emr_bridge` | 19 | [`API.md`](emr_bridge/API.md) |
| [`events`](events/README.md) | `events` | 30 | [`API.md`](events/API.md) |
| [`fhir`](fhir/README.md) | `fhir` | 17 | [`API.md`](fhir/API.md) |
| [`governor`](governor/README.md) | `governor` | 32 | [`API.md`](governor/API.md) |
| [`identity`](identity/README.md) | `identity` | 42 | [`API.md`](identity/API.md) |
| [`key_manager`](key_manager/README.md) | `key_manager` | 25 | [`API.md`](key_manager/API.md) |
| [`metering`](metering/README.md) | `metering` | 34 | [`API.md`](metering/API.md) |
| [`orchestrator`](orchestrator/README.md) | `orchestrator` | 13 | [`API.md`](orchestrator/API.md) |
| [`staking`](staking/README.md) | `staking` | 65 | [`API.md`](staking/API.md) |
| [`state_channel`](state_channel/README.md) | `retinax-state-channel` | 23 | [`API.md`](state_channel/API.md) |
| [`timelock`](timelock/README.md) | `timelock` | 16 | [`API.md`](timelock/API.md) |
| [`treasury`](treasury/README.md) | `treasury` | 27 | [`API.md`](treasury/API.md) |
| [`vault`](vault/README.md) | `vault` | 28 | [`API.md`](vault/API.md) |
| [`vision_records`](vision_records/README.md) | `vision_records` | 136 | [`API.md`](vision_records/API.md) |
| [`zk_verifier`](zk_verifier/README.md) | `zk_verifier` | 27 | [`API.md`](zk_verifier/API.md) |
| [`zk_voting`](zk_voting/README.md) | `zk_voting` | 19 | [`API.md`](zk_voting/API.md) |

## Build and test

Run one crate:

```bash
cargo build -p <package> --target wasm32-unknown-unknown --release
cargo test -p <package>
```

Run the full workspace:

```bash
cargo test
```

## Conventions

- Each crate keeps its README and `API.md` next to its `Cargo.toml`.
- Shared code belongs in `common`.
- Time values are ledger timestamps unless a document says otherwise.
- Error codes and storage keys follow `docs/error-codes.md` and `docs/storage-key-conventions.md`.

## Related documents

- [Repository README](../README.md)
- [Documentation index](../docs/README.md)
- [Smart contract contributing](../docs/smart-contract-contributing.md)
- [Testing guide](../docs/testing.md)
