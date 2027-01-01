# clinical_records public interface

Stores and manages clinical record lifecycles, consent, and access grants.

This file lists the public functions found in `contracts/clinical_records/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize( env: Env, admin: Address, vision_records: Address, access_control: Option<Address>, )` | `Result<(), ContractError>` |
| `get_admin(env: Env)` | `Result<Address, ContractError>` |
| `set_vision_records_contract( env: Env, admin: Address, vision_records: Address, )` | `Result<(), ContractError>` |
| `get_vision_records_contract(env: Env)` | `Option<Address>` |
| `set_access_control_contract( env: Env, admin: Address, access_control: Address, )` | `Result<(), ContractError>` |
| `get_access_control_contract(env: Env)` | `Option<Address>` |
| `upgrade( env: Env, admin: Address, new_wasm_hash: BytesN<32>, )` | `Result<(), ContractError>` |
| `get_schema_version(env: Env)` | `u32` |
| `migrate(env: Env, admin: Address, target_version: u32)` | `Result<(), ContractError>` |
| `get_examination_version( env: Env, caller: Address, record_id: u64, )` | `Result<u32, ContractError>` |
| `migrate_examination( env: Env, caller: Address, record_id: u64, target_version: u32, )` | `Result<u32, ContractError>` |
| `get_prescription_version( env: Env, caller: Address, rx_id: u64, )` | `Result<u32, ContractError>` |
| `migrate_prescription( env: Env, caller: Address, rx_id: u64, target_version: u32, )` | `Result<u32, ContractError>` |
| `start_session( env: Env, principal: Address, session_key: Address, max_level: AuthLevel, ttl_seconds: u64, )` | `Result<ClinicalSession, ContractError>` |
| `revoke_session( env: Env, principal: Address, session_key: Address, )` | `Result<(), ContractError>` |
| `get_session(env: Env, session_key: Address)` | `Option<ClinicalSession>` |
| `add_eye_examination( env: Env, caller: Address, record_id: u64, visual_acuity: VisualAcuity, iop: IntraocularPressure, slit_lamp: SlitLampFindings, visual_field: OptVisualField, retina_imaging: OptRetinalImaging, fundus_photo: OptFundusPhotography, clinical_notes: String, )` | `Result<(), ContractError>` |
| `validate_examination_terminology( env: Env, visual_acuity: VisualAcuity, iop: IntraocularPressure, slit_lamp: SlitLampFindings, )` | `Vec<ClinicalWarning>` |
| `set_examination_patient( env: Env, caller: Address, record_id: u64, patient: Address, )` | `Result<(), ContractError>` |
| `get_eye_examination( env: Env, caller: Address, record_id: u64, )` | `Result<EyeExamination, ContractError>` |
| `get_eye_examination_fhir( env: Env, caller: Address, record_id: u64, subject_id: String, )` | `Result<Vec<Observation>, ContractError>` |
| `get_prescription_fhir( env: Env, caller: Address, id: u64, subject_id: String, )` | `Result<MedicationRequest, ContractError>` |
| `prepare_add_prescription( env: Env, caller: Address, patient: Address, provider: Address, prescription_data: PrescriptionData, )` | `Result<u64, ContractError>` |
| `commit_add_prescription( env: Env, caller: Address, rx_id: u64, )` | `Result<(), ContractError>` |
| `rollback_add_prescription( env: Env, caller: Address, rx_id: u64, )` | `Result<(), ContractError>` |
| `prepare_add_prescriptions( env: Env, caller: Address, prescriptions: Vec<BatchPrescriptionInput>, )` | `Result<Vec<u64>, ContractError>` |
| `commit_add_prescriptions( env: Env, caller: Address, rx_ids: Vec<u64>, )` | `Result<(), ContractError>` |
| `rollback_add_prescriptions( env: Env, caller: Address, rx_ids: Vec<u64>, )` | `Result<(), ContractError>` |
| `get_prescription_count(env: Env)` | `u64` |
| `get_prescription( env: Env, caller: Address, id: u64, )` | `Result<Prescription, ContractError>` |
| `export_eye_examination_fhir( env: Env, caller: Address, record_id: u64, )` | `Result<Bytes, ContractError>` |
| `export_prescription_fhir( env: Env, caller: Address, id: u64, )` | `Result<Bytes, ContractError>` |

## Error types

### `ContractError`

```text
AlreadyInitialized = 1
NotInitialized = 2
Unauthorized = 3
InvalidInput = 4
InvalidRecordType = 5
RecordNotFound = 6
InvalidPhase = 7
SessionExpired = 8
InsufficientAuthLevel = 9
InvalidVersion = 10
AlreadyMigrated = 11
```

## Related documents

- [`README.md`](README.md)
- [`docs/api/clinical_records.md`](../../docs/api/clinical_records.md)
