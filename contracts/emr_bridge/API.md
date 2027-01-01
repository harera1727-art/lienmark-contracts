# emr_bridge public interface

Syncs records between external EMR systems and on-chain records.

This file lists the public functions found in `contracts/emr_bridge/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), EmrBridgeError>` |
| `get_admin(env: Env)` | `Result<Address, EmrBridgeError>` |
| `register_provider( env: Env, caller: Address, provider_id: String, name: String, emr_system: EmrSystem, endpoint_url: String, data_format: DataFormat, )` | `Result<EmrProvider, EmrBridgeError>` |
| `activate_provider( env: Env, caller: Address, provider_id: String, )` | `Result<(), EmrBridgeError>` |
| `suspend_provider( env: Env, caller: Address, provider_id: String, )` | `Result<(), EmrBridgeError>` |
| `get_provider(env: Env, provider_id: String)` | `Result<EmrProvider, EmrBridgeError>` |
| `list_providers_page(env: Env, start: u32, limit: u32)` | `Vec<String>` |
| `list_providers(env: Env)` | `Vec<String>` |
| `record_data_exchange( env: Env, caller: Address, exchange_id: String, provider_id: String, patient_id: String, direction: ExchangeDirection, data_format: DataFormat, resource_type: String, record_hash: String, )` | `Result<DataExchangeRecord, EmrBridgeError>` |
| `update_exchange_status( env: Env, caller: Address, exchange_id: String, new_status: SyncStatus, )` | `Result<(), EmrBridgeError>` |
| `process_retries( env: Env, caller: Address, limit: u32, )` | `Result<Vec<String>, EmrBridgeError>` |
| `get_exchange( env: Env, exchange_id: String, )` | `Result<DataExchangeRecord, EmrBridgeError>` |
| `get_patient_exchanges_page( env: Env, patient_id: String, start: u32, limit: u32, )` | `Vec<String>` |
| `get_patient_exchanges(env: Env, patient_id: String)` | `Vec<String>` |
| `create_field_mapping( env: Env, caller: Address, mapping_id: String, provider_id: String, source_field: String, target_field: String, transform_rule: String, )` | `Result<FieldMapping, EmrBridgeError>` |
| `get_field_mapping(env: Env, mapping_id: String)` | `Result<FieldMapping, EmrBridgeError>` |
| `get_provider_mappings(env: Env, provider_id: String)` | `Vec<String>` |
| `verify_sync( env: Env, caller: Address, verification_id: String, exchange_id: String, source_hash: String, target_hash: String, discrepancies: Vec<String>, )` | `Result<SyncVerification, EmrBridgeError>` |
| `get_verification( env: Env, verification_id: String, )` | `Result<SyncVerification, EmrBridgeError>` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/emr_bridge.md`](../../docs/api/emr_bridge.md)
