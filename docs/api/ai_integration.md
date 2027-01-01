# ai_integration Contract API Reference

## Contract Purpose

Registers AI providers, tracks analysis requests and results, records anomaly flags, and computes provider reputation.

## Public Functions

The interface below is taken from `contracts/ai_integration/src`.

### `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, anomaly_threshold_bps: u32, )` | `Result<(), AiIntegrationError>` |
| `get_admin(env: Env)` | `Result<Address, AiIntegrationError>` |
| `is_initialized(env: Env)` | `bool` |
| `set_access_control( env: Env, caller: Address, access_control: Address, )` | `Result<(), AiIntegrationError>` |
| `get_access_control(env: Env)` | `Option<Address>` |
| `set_anomaly_threshold( env: Env, caller: Address, anomaly_threshold_bps: u32, )` | `Result<(), AiIntegrationError>` |
| `get_anomaly_threshold(env: Env)` | `Result<u32, AiIntegrationError>` |
| `register_provider( env: Env, caller: Address, provider_id: u32, operator: Address, name: String, model: String, endpoint_hash: String, )` | `Result<(), AiIntegrationError>` |
| `set_provider_status( env: Env, caller: Address, provider_id: u32, status: ProviderStatus, )` | `Result<(), AiIntegrationError>` |
| `get_provider(env: Env, provider_id: u32)` | `Result<AiProvider, AiIntegrationError>` |
| `submit_analysis_request( env: Env, caller: Address, provider_id: u32, patient: Address, record_id: u64, input_hash: String, task_type: String, )` | `Result<u64, AiIntegrationError>` |
| `submit_pinned_analysis_request( env: Env, caller: Address, provider_id: u32, patient: Address, record_id: u64, input_hash: String, task_type: String, pinned_model_version: u32, )` | `Result<u64, AiIntegrationError>` |
| `set_model_version( env: Env, caller: Address, provider_id: u32, model_version: u32, )` | `Result<(), AiIntegrationError>` |
| `store_analysis_result( env: Env, caller: Address, request_id: u64, output_hash: String, confidence_bps: u32, anomaly_score_bps: u32, )` | `Result<RequestStatus, AiIntegrationError>` |
| `verify_analysis_result( env: Env, caller: Address, request_id: u64, accepted: bool, verification_hash: String, )` | `Result<(), AiIntegrationError>` |
| `get_provider_reputation( env: Env, provider_id: u32, )` | `Result<Option<u32>, AiIntegrationError>` |
| `get_analysis_request( env: Env, request_id: u64, )` | `Result<AnalysisRequest, AiIntegrationError>` |
| `get_analysis_result( env: Env, request_id: u64, )` | `Result<AnalysisResult, AiIntegrationError>` |
| `get_flagged_requests_page( env: Env, start: u32, limit: u32, )` | `Result<Vec<u64>, AiIntegrationError>` |
| `get_flagged_requests(env: Env)` | `Result<Vec<u64>, AiIntegrationError>` |

## Error Codes

### `AiIntegrationError`

```text
NotInitialized = 1
AlreadyInitialized = 2
Unauthorized = 3
ProviderNotFound = 4
ProviderAlreadyExists = 5
ProviderInactive = 6
InvalidInput = 7
RequestNotFound = 8
InvalidState = 9
ResultAlreadyExists = 10
ResultNotFound = 11
ModelVersionMismatch = 12
```

## Source

- [`contracts/ai_integration/README.md`](../../contracts/ai_integration/README.md)
- [`contracts/ai_integration/API.md`](../../contracts/ai_integration/API.md)
