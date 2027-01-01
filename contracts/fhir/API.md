# fhir public interface

Registers and validates FHIR resources on-chain.

This file lists the public functions found in `contracts/fhir/src` at the current revision. Signatures come directly from the source files.

## `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | — |
| `register_resource(env: Env, admin: Address, id: String, payload: Bytes)` | — |
| `get_resource(env: Env, id: String)` | `Bytes` |
| `migrate_resource(env: Env, admin: Address, id: String, target_version: u32)` | — |
| `update_resource(env: Env, admin: Address, id: String, payload: Bytes)` | — |
| `delete_resource(env: Env, admin: Address, id: String)` | — |
| `map_minimal_patient( _env: Env, id: String, active: bool, )` | `Result<MinimalPatient, FhirError>` |
| `create_patient( _env: Env, id: String, identifier: String, name: String, gender: Gender, birth_date: u64, )` | `Patient` |
| `validate_patient(_env: Env, patient: Patient)` | `bool` |
| `map_diagnostic_report( _env: Env, report: DiagnosticReport, )` | `Result<DiagnosticReport, FhirError>` |
| `create_observation( _env: Env, id: String, status: ObservationStatus, code_system: String, code_value: String, subject_id: String, value: String, effective_datetime: u64, )` | `Observation` |
| `validate_observation(_env: Env, observation: Observation)` | `bool` |
| `validate_observation_r4(_env: Env, observation: Observation)` | `Result<(), FhirError>` |
| `validate_eye_exam_observation( _env: Env, observation: Observation, )` | `Result<(), FhirError>` |
| `validate_medication_request( _env: Env, request: MedicationRequest, )` | `Result<(), FhirError>` |
| `validate_allergy_intolerance( _env: Env, allergy: AllergyIntolerance, )` | `Result<(), FhirError>` |
| `validate_appointment(_env: Env, appointment: Appointment)` | `Result<(), FhirError>` |

## Related documents

- [`README.md`](README.md)
- [`docs/api/fhir.md`](../../docs/api/fhir.md)
