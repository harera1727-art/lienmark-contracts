# vision_records Contract API Reference

## Contract Purpose

Manages eye-care records, appointments, prescriptions, insurance, audit, retention, and access control.

## Public Functions

The interface below is taken from `contracts/vision_records/src`.

### `src/access_grants.rs`

| Function | Returns |
|---|---|
| `grant_access( env: Env, caller: Address, patient: Address, grantee: Address, level: AccessLevel, duration_seconds: u64, )` | `Result<(), ContractError>` |
| `grant_access_batch( env: Env, patient: Address, grants: Vec<BatchGrantInput>, )` | `Result<(), ContractError>` |
| `check_access(env: Env, patient: Address, grantee: Address)` | `AccessLevel` |
| `grant_record_access( env: Env, patient: Address, grantee: Address, record_id: u64, level: AccessLevel, duration_seconds: u64, )` | `Result<(), ContractError>` |
| `check_record_access(env: Env, record_id: u64, grantee: Address)` | `AccessLevel` |
| `revoke_record_access( env: Env, patient: Address, grantee: Address, record_id: u64, )` | `Result<(), ContractError>` |
| `grant_consent( env: Env, patient: Address, grantee: Address, consent_type: ConsentType, duration_seconds: u64, )` | `Result<(), ContractError>` |
| `revoke_consent( env: Env, patient: Address, grantee: Address, )` | `Result<(), ContractError>` |
| `purge_expired_consent(env: Env, patient: Address, grantee: Address)` | `bool` |
| `purge_expired_consents(env: Env, patient: Address, grantee: Address)` | `bool` |
| `revoke_access( env: Env, patient: Address, grantee: Address, )` | `Result<(), ContractError>` |
| `check_emergency_access( env: Env, patient: Address, requester: Address, )` | `Option<EmergencyAccess>` |
| `get_emergency_audit_trail(env: Env, access_id: u64)` | `Vec<EmergencyAuditEntry>` |
| `get_emergency_access_report(env: Env, patient: Address)` | `Vec<EmergencyAccessReport>` |
| `access_record_via_emergency( env: Env, requester: Address, patient: Address, record_id: Option<u64>, )` | `Result<(), ContractError>` |
| `grant_guardian_access( env: Env, dependent: Address, guardian: Address, scope: GuardianScope, expires_at: Option<u64>, )` | `Result<(), ContractError>` |
| `revoke_guardian_access( env: Env, dependent: Address, guardian: Address, )` | `Result<(), ContractError>` |
| `check_guardian_access( env: Env, dependent: Address, guardian: Address, )` | `Option<GuardianScope>` |
| `get_guardians(env: Env, dependent: Address)` | `Vec<Address>` |
| `get_dependents(env: Env, guardian: Address)` | `Vec<Address>` |
| `get_guardian_relationship( env: Env, dependent: Address, guardian: Address, )` | `Option<GuardianRelationship>` |
| `transfer_control_from_guardians( env: Env, dependent: Address, )` | `Result<(), ContractError>` |

### `src/admin.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), ContractError>` |
| `get_admin(env: Env)` | `Result<Address, ContractError>` |
| `is_initialized(env: Env)` | `bool` |
| `set_clinical_records_contract( env: Env, admin: Address, clinical_records: Address, )` | `Result<(), ContractError>` |
| `get_clinical_records_contract(env: Env)` | `Option<Address>` |
| `propose_admin( env: Env, current_admin: Address, new_admin: Address, )` | `Result<(), ContractError>` |
| `accept_admin(env: Env, new_admin: Address)` | `Result<(), ContractError>` |
| `cancel_admin_transfer(env: Env, current_admin: Address)` | `Result<(), ContractError>` |
| `get_pending_admin(env: Env)` | `Option<Address>` |
| `set_rate_limit_config( env: Env, caller: Address, max_requests_per_window: u64, window_duration_seconds: u64, proposal_id: u64, )` | `Result<(), ContractError>` |
| `set_encryption_key( env: Env, caller: Address, version: String, key: String, proposal_id: u64, )` | `Result<(), ContractError>` |
| `set_key_manager( env: Env, caller: Address, manager: Address, root_key_id: BytesN<32>, )` | `Result<(), ContractError>` |
| `set_metering_contract( env: Env, caller: Address, metering: Option<Address>, )` | `Result<(), ContractError>` |
| `get_metering_contract(env: Env)` | `Option<Address>` |
| `get_rate_limit_config(env: Env)` | `Option<(u64, u64)>` |
| `set_whitelist_enabled( env: Env, caller: Address, enabled: bool, )` | `Result<(), ContractError>` |
| `add_to_whitelist(env: Env, caller: Address, user: Address)` | `Result<(), ContractError>` |
| `remove_from_whitelist( env: Env, caller: Address, user: Address, )` | `Result<(), ContractError>` |
| `is_whitelist_enabled(env: Env)` | `bool` |
| `is_whitelisted(env: Env, user: Address)` | `bool` |
| `get_admin_tier(env: Env, admin: Address)` | `Option<AdminTier>` |
| `promote_admin( env: Env, caller: Address, target: Address, tier: AdminTier, )` | `Result<(), ContractError>` |
| `demote_admin(env: Env, caller: Address, target: Address)` | `Result<(), ContractError>` |

### `src/archive.rs`

| Function | Returns |
|---|---|
| `archive_record( env: Env, caller: Address, record_id: u64, reason: String, )` | `Result<(), ContractError>` |
| `restore_record(env: Env, caller: Address, record_id: u64)` | `Result<(), ContractError>` |
| `is_record_archived(env: Env, record_id: u64)` | `bool` |
| `get_archive_info(env: Env, record_id: u64)` | `Option<ArchiveInfo>` |
| `get_archived_records( env: Env, caller: Address, patient: Address, )` | `Result<Vec<u64>, ContractError>` |

### `src/lib.rs`

| Function | Returns |
|---|---|
| `has_permission_unified(env: &Env, user: &Address, permission: &Permission)` | `bool` |
| `has_delegated_permission_unified( env: &Env, delegator: &Address, delegatee: &Address, permission: &Permission, )` | `bool` |

### `src/multisig.rs`

| Function | Returns |
|---|---|
| `configure_multisig( env: Env, caller: Address, signers: soroban_sdk::Vec<Address>, threshold: u32, )` | `Result<(), ContractError>` |
| `propose_admin_action( env: Env, proposer: Address, action: Symbol, data_hash: BytesN<32>, )` | `Result<u64, ContractError>` |
| `approve_admin_action( env: Env, approver: Address, proposal_id: u64, )` | `Result<(), ContractError>` |
| `get_multisig_config(env: Env)` | `Option<multisig::MultisigConfig>` |
| `get_proposal(env: Env, proposal_id: u64)` | `Option<multisig::Proposal>` |

### `src/permissions.rs`

| Function | Returns |
|---|---|
| `grant_custom_permission( env: Env, caller: Address, user: Address, permission: Permission, )` | `Result<(), ContractError>` |
| `revoke_custom_permission( env: Env, caller: Address, user: Address, permission: Permission, )` | `Result<(), ContractError>` |
| `delegate_role( env: Env, delegator: Address, delegatee: Address, role: Role, expires_at: u64, )` | `Result<(), ContractError>` |
| `pause_contract( env: Env, caller: Address, scope: circuit_breaker::PauseScope, )` | `Result<(), ContractError>` |
| `resume_contract( env: Env, caller: Address, scope: circuit_breaker::PauseScope, )` | `Result<(), ContractError>` |
| `create_acl_group( env: Env, caller: Address, group_name: String, permissions: Vec<Permission>, )` | `Result<(), ContractError>` |
| `add_user_to_group( env: Env, caller: Address, user: Address, group_name: String, )` | `Result<(), ContractError>` |
| `remove_user_from_group( env: Env, caller: Address, user: Address, group_name: String, )` | `Result<(), ContractError>` |
| `get_user_groups(env: Env, user: Address)` | `Vec<String>` |
| `check_permission(env: Env, user: Address, permission: Permission)` | `bool` |
| `purge_expired_role_assignment(env: Env, user: Address)` | `bool` |
| `purge_expired_role_assignments(env: Env, user: Address)` | `bool` |
| `set_access_control( env: Env, admin: Address, access_control: Address, )` | `Result<(), ContractError>` |
| `get_access_control(env: Env)` | `Option<Address>` |
| `create_access_policy( env: Env, caller: Address, policy_id: String, name: String, required_role: Role, time_restriction: TimeRestriction, required_credential: CredentialType, min_sensitivity_level: SensitivityLevel, consent_required: bool, )` | `Result<(), ContractError>` |
| `set_user_credential( env: Env, caller: Address, user: Address, credential: CredentialType, )` | `Result<(), ContractError>` |
| `set_record_sensitivity( env: Env, caller: Address, record_id: u64, sensitivity: SensitivityLevel, )` | `Result<(), ContractError>` |

### `src/prescriptions.rs`

| Function | Returns |
|---|---|
| `prepare_add_prescription( env: Env, patient: Address, provider: Address, prescription_data: prescription::PrescriptionData, )` | `Result<u64, ContractError>` |
| `commit_add_prescription(env: Env, rx_id: u64)` | `Result<(), ContractError>` |
| `rollback_add_prescription(env: Env, rx_id: u64)` | `Result<(), ContractError>` |
| `get_prescription_count(env: Env)` | `u64` |

### `src/profile.rs`

| Function | Returns |
|---|---|
| `create_profile( env: Env, caller: Address, patient: Address, date_of_birth_hash: String, gender_hash: String, blood_type_hash: String, )` | `Result<PatientProfile, ContractError>` |
| `update_demographics( env: Env, caller: Address, patient: Address, date_of_birth_hash: String, gender_hash: String, blood_type_hash: String, )` | `Result<PatientProfile, ContractError>` |
| `update_emergency_contact( env: Env, caller: Address, patient: Address, contact: Option<EmergencyContact>, )` | `Result<(), ContractError>` |
| `update_insurance( env: Env, caller: Address, patient: Address, insurance_info: Option<InsuranceInfo>, )` | `Result<(), ContractError>` |
| `get_insurance( env: Env, caller: Address, patient: Address, )` | `Result<OptionalInsuranceInfo, ContractError>` |
| `add_medical_history_reference( env: Env, caller: Address, patient: Address, reference: String, )` | `Result<(), ContractError>` |
| `get_profile(env: Env, patient: Address)` | `Result<PatientProfile, ContractError>` |
| `profile_exists(env: Env, patient: Address)` | `bool` |

### `src/provenance.rs`

| Function | Returns |
|---|---|
| `trace_record_ancestors( env: Env, record_id: u64, max_depth: u32, )` | `retinax_common::lineage::TraversalResult` |
| `trace_record_descendants( env: Env, record_id: u64, max_depth: u32, )` | `retinax_common::lineage::TraversalResult` |
| `export_record_dag(env: Env, record_id: u64, max_depth: u32)` | `ProvenanceExport` |
| `verify_record_provenance( env: Env, record_id: u64, max_depth: u32, )` | `retinax_common::lineage::VerificationResult` |
| `check_lineage_based_access( env: Env, record_id: u64, requester: Address, max_depth: u32, )` | `LineageAccessResult` |
| `collect_lineage_actors(env: Env, record_id: u64, max_depth: u32)` | `Vec<Address>` |
| `transition_record_state( env: Env, caller: Address, record_id: u64, to_state: LifecycleState, retention_until: u64, expires_at: u64, prerequisites_met: bool, )` | `Result<TransitionRecord, ContractError>` |
| `export_state_machine_dot(env: Env, kind: String)` | `String` |

### `src/provider_registry.rs`

| Function | Returns |
|---|---|
| `register_provider( env: Env, caller: Address, provider: Address, name: String, licenses: Vec<provider::License>, specialties: Vec<String>, certifications: Vec<provider::Certification>, locations: Vec<provider::Location>, )` | `Result<u64, ContractError>` |
| `get_provider(env: Env, provider: Address)` | `Result<Provider, ContractError>` |
| `verify_provider( env: Env, caller: Address, provider: Address, status: VerificationStatus, )` | `Result<(), ContractError>` |
| `update_provider_profile( env: Env, caller: Address, provider: Address, name: String, licenses: Vec<provider::License>, specialties: Vec<String>, certifications: Vec<provider::Certification>, locations: Vec<provider::Location>, )` | `Result<(), ContractError>` |
| `get_providers_by_specialty(env: Env, specialty: String)` | `Vec<Address>` |
| `get_providers_by_status(env: Env, status: VerificationStatus)` | `Vec<Address>` |
| `is_provider_verified(env: Env, provider: Address)` | `bool` |

### `src/records.rs`

| Function | Returns |
|---|---|
| `add_record( env: Env, caller: Address, patient: Address, provider: Address, record_type: RecordType, data_hash: String, )` | `Result<u64, ContractError>` |
| `add_records( env: Env, provider: Address, records: Vec<BatchRecordInput>, )` | `Result<Vec<u64>, ContractError>` |
| `get_record( env: Env, caller: Address, record_id: u64, )` | `Result<VisionRecord, ContractError>` |
| `add_eye_examination( env: Env, caller: Address, record_id: u64, visual_acuity: VisualAcuity, iop: IntraocularPressure, slit_lamp: SlitLampFindings, visual_field: OptVisualField, retina_imaging: OptRetinalImaging, fundus_photo: OptFundusPhotography, clinical_notes: String, )` | `Result<(), ContractError>` |
| `update_examination_versioned( env: Env, caller: Address, record_id: u64, expected_version: u64, node_id: u32, visual_acuity: VisualAcuity, iop: IntraocularPressure, slit_lamp: SlitLampFindings, visual_field: OptVisualField, retina_imaging: OptRetinalImaging, fundus_photo: OptFundusPhotography, clinical_notes: String, changed_fields: Vec<FieldChange>, )` | `Result<UpdateOutcome, ContractError>` |
| `get_eye_examination( env: Env, caller: Address, record_id: u64, )` | `Result<EyeExamination, ContractError>` |
| `get_record_history( env: Env, caller: Address, record_id: u64, )` | `Result<Vec<ExaminationVersion>, ContractError>` |
| `get_record_version_stamp(env: Env, record_id: u64)` | `VersionStamp` |
| `set_record_resolution_strategy( env: Env, caller: Address, record_id: u64, strategy: ResolutionStrategy, )` | `Result<(), ContractError>` |
| `get_record_conflicts(env: Env, record_id: u64)` | `Vec<ConflictEntry>` |
| `get_pending_conflicts(env: Env)` | `Vec<ConflictEntry>` |
| `resolve_conflict( env: Env, caller: Address, conflict_id: u64, record_id: u64, )` | `Result<(), ContractError>` |
| `get_patient_records(env: Env, patient: Address)` | `Vec<u64>` |
| `get_record_count(env: Env)` | `u64` |
| `get_records_by_ids(env: Env, ids: Vec<u64>)` | `Result<Vec<VisionRecord>, ContractError>` |
| `get_patient_records_paginated( env: Env, patient: Address, offset: u32, limit: u32, )` | `PaginatedRecordIds` |
| `get_records( env: Env, offset: u32, limit: u32, )` | `Result<PaginatedRecords, ContractError>` |
| `export_patient_data( env: Env, caller: Address, patient: Address, format: portability::PortabilityFormat, offset: u32, limit: u32, )` | `Result<Bytes, ContractError>` |
| `export_patient_data_page( env: Env, caller: Address, patient: Address, format: portability::PortabilityFormat, cursor: u32, limit: u32, )` | `Result<portability::ExportPage, ContractError>` |
| `set_retention_period( env: Env, admin: Address, record_type: RecordType, retention_seconds: u64, )` | `Result<(), ContractError>` |
| `get_retention_period(env: Env, record_type: RecordType)` | `u64` |
| `purge_expired_record(env: Env, record_id: u64)` | `bool` |
| `purge_expired_records(env: Env, record_id: u64)` | `bool` |
| `purge_expired_records_batch(env: Env, record_ids: Vec<u64>)` | `u32` |

### `src/transactions.rs`

| Function | Returns |
|---|---|
| `prepare_register_user( env: Env, caller: Address, user: Address, role: Role, name: String, )` | `Result<(), ContractError>` |
| `commit_register_user( env: Env, caller: Address, user: Address, role: Role, name: String, )` | `Result<(), ContractError>` |
| `rollback_register_user( env: Env, user: Address, _role: Role, _name: String, )` | `Result<(), ContractError>` |
| `prepare_add_record( env: Env, caller: Address, patient: Address, provider: Address, record_type: RecordType, data_hash: String, )` | `Result<u64, ContractError>` |
| `commit_add_record(env: Env, record_id: u64)` | `Result<(), ContractError>` |
| `rollback_add_record(env: Env, record_id: u64)` | `Result<(), ContractError>` |
| `prepare_grant_access( env: Env, caller: Address, patient: Address, grantee: Address, access_level: AccessLevel, expires_at: Option<u64>, )` | `Result<(), ContractError>` |
| `commit_grant_access( env: Env, patient: Address, grantee: Address, )` | `Result<(), ContractError>` |
| `rollback_grant_access( env: Env, patient: Address, grantee: Address, )` | `Result<(), ContractError>` |

### `src/user.rs`

| Function | Returns |
|---|---|
| `register_user( env: Env, caller: Address, user: Address, role: Role, name: String, )` | `Result<(), ContractError>` |
| `get_user(env: Env, user: Address)` | `Result<User, ContractError>` |

## Source

- [`contracts/vision_records/README.md`](../../contracts/vision_records/README.md)
- [`contracts/vision_records/API.md`](../../contracts/vision_records/API.md)
