# common Contract API Reference

## Contract Purpose

Shared Rust library with common errors, storage helpers, auth, multisig, rate limits, migration, and utility types.

## Public Functions

The interface below is taken from `contracts/common/src`.

### `src/admin_tiers.rs`

| Function | Returns |
|---|---|
| `rank(&self)` | `u32` |
| `has_at_least(&self, min_tier: &AdminTier)` | `bool` |
| `set_admin_tier(env: &Env, admin: &Address, tier: AdminTier)` | — |
| `get_admin_tier(env: &Env, admin: &Address)` | `Option<AdminTier>` |
| `remove_admin_tier(env: &Env, admin: &Address)` | — |
| `require_tier(env: &Env, caller: &Address, min_tier: &AdminTier)` | `bool` |
| `set_super_admin(env: &Env, admin: &Address)` | — |
| `get_super_admin(env: &Env)` | `Option<Address>` |
| `promote_admin(env: &Env, caller: &Address, target: &Address, tier: AdminTier)` | `bool` |
| `demote_admin(env: &Env, caller: &Address, target: &Address)` | `bool` |
| `list_admins(env: &Env)` | `Vec<Address>` |
| `track_admin(env: &Env, admin: &Address)` | — |
| `untrack_admin(env: &Env, admin: &Address)` | — |

### `src/concurrency.rs`

| Function | Returns |
|---|---|
| `get_record_version(env: &Env, record_id: u64)` | `u64` |
| `get_record_clock(env: &Env, record_id: u64)` | `VectorClock` |
| `set_resolution_strategy(env: &Env, record_id: u64, strategy: &ResolutionStrategy)` | — |
| `get_resolution_strategy(env: &Env, record_id: u64)` | `ResolutionStrategy` |
| `init_record_version(env: &Env, record_id: u64, node_id: u32)` | `VersionStamp` |
| `compare_and_swap( env: &Env, record_id: u64, expected_version: u64, node_id: u32, provider: &Address, changed_fields: &Vec<FieldChange>, )` | `UpdateOutcome` |
| `save_field_snapshot(env: &Env, record_id: u64, fields: &Vec<FieldChange>)` | — |
| `get_pending_conflicts(env: &Env)` | `Vec<ConflictEntry>` |
| `get_record_conflicts(env: &Env, record_id: u64)` | `Vec<ConflictEntry>` |
| `resolve_conflict(env: &Env, conflict_id: u64, resolver: &Address)` | `bool` |
| `get_version_stamp(env: &Env, record_id: u64)` | `VersionStamp` |

### `src/conflict_resolver.rs`

| Function | Returns |
|---|---|
| `resolve( env: &Env, strategy: ResolutionStrategy, matched: &Vec<(PolicyDefinition, PolicyEffect)>, )` | `ResolutionResult` |

### `src/consent.rs`

| Function | Returns |
|---|---|
| `validate_consent_string(s: &str, min_len: usize, max_len: usize)` | `Result<(), CommonError>` |
| `validate_consent_id(id: &str)` | `Result<(), CommonError>` |
| `validate_subject(subject: &str)` | `Result<(), CommonError>` |
| `validate_grantee(grantee: &str)` | `Result<(), CommonError>` |
| `get_status_at(&self, now: u64)` | `ConsentStatus` |
| `to_attribute(&self, now: u64)` | `ConsentAttribute` |
| `grant( &mut self, id: &str, subject: &str, grantee: &str, ctype: ConsentType, now: u64, ttl_secs: Option<u64>, )` | `Result<(), CommonError>` |
| `revoke(&mut self, id: &str)` | `Result<(), CommonError>` |
| `is_active(&self, id: &str, now: u64)` | `Result<bool, CommonError>` |
| `get_consent_attribute( &self, id: &str, now: u64, )` | `Result<Option<ConsentAttribute>, CommonError>` |
| `get_consent_status(&self, id: &str, now: u64)` | `Result<ConsentStatus, CommonError>` |
| `get_active_consents_for_grantee( &self, grantee: &str, now: u64, )` | `Result<Vec<ConsentAttribute>, CommonError>` |
| `get_active_consents_for_subject( &self, subject: &str, now: u64, )` | `Result<Vec<ConsentAttribute>, CommonError>` |

### `src/hardening_592_595_601_602.rs`

| Function | Returns |
|---|---|
| `allow_key_call( state: &mut RateLimiterState, cfg: &RateLimiterConfig, now: u64, )` | `bool` |
| `master_key_authorized( legacy_admin_allowed: bool, threshold: Option<u32>, approvals: u32, )` | `bool` |
| `event_payload_matches( actual_topics: &[&str], actual_fields: &[&str], expected_topics: &[&str], expected_fields: &[&str], )` | `bool` |

### `src/keys.rs`

| Function | Returns |
|---|---|
| `new(master: Bytes)` | `Self` |
| `encrypt(&self, env: &Env, plaintext: String)` | `String` |
| `decrypt(&self, env: &Env, ciphertext: String)` | `Option<String>` |
| `hex_to_bytes(env: &Env, hexstr: String)` | `Option<Bytes>` |
| `record(&mut self, actor: &str, action: &str, target: &str, now: u64)` | — |
| `query(&self)` | `&[AuditEntry]` |
| `new(master: StdVec<u8>)` | `Self` |
| `create_data_key(&mut self, id: &str, key: StdVec<u8>, ttl: Option<u64>, now: u64)` | — |
| `rotate_master(&mut self, new_master: StdVec<u8>)` | — |
| `rotate_master_secure( &mut self, new_master: StdVec<u8>, audit: &mut AuditLog, actor: &str, now: u64, )` | — |
| `get_key(&self, id: &str)` | `Option<&DataKey>` |
| `encrypt(&self, key_id: Option<&str>, plaintext: &str)` | `StdString` |
| `decrypt(&self, key_id: Option<&str>, ciphertext_hex: &str)` | `Option<StdString>` |
| `hex_to_bytes(hexstr: &str)` | `Option<StdVec<u8>>` |
| `bytes_to_hex(bytes: &[u8])` | `StdString` |

### `src/lib.rs`

| Function | Returns |
|---|---|
| `soroban_str_to_std(s: &soroban_sdk::String)` | `alloc::string::String` |

### `src/lineage.rs`

| Function | Returns |
|---|---|
| `discriminant(&self)` | `u32` |
| `genesis_commitment( env: &Env, record_id: u64, creator: &Address, created_at: u64, tag: &str, )` | `BytesN<32>` |
| `extend_commitment( env: &Env, node: &LineageNode, parent_commitment: &BytesN<32>, )` | `BytesN<32>` |
| `compute_edge_commitment( env: &Env, source_id: u64, target_id: u64, kind: &RelationshipKind, actor: &Address, timestamp: u64, edge_id: u64, )` | `BytesN<32>` |
| `create_node( env: &Env, record_id: u64, creator: Address, record_type_tag: &str, origin_contract: Option<String>, )` | `(LineageNode, bool)` |
| `get_node(env: &Env, record_id: u64)` | `Option<LineageNode>` |
| `save_node(env: &Env, node: &LineageNode)` | — |
| `add_edge( env: &Env, source_id: u64, target_id: u64, kind: RelationshipKind, actor: Address, metadata_hash: Option<BytesN<32>>, )` | `LineageEdge` |
| `get_edge(env: &Env, edge_id: u64)` | `Option<LineageEdge>` |
| `get_out_edges(env: &Env, record_id: u64)` | `Vec<LineageEdge>` |
| `get_in_edges(env: &Env, record_id: u64)` | `Vec<LineageEdge>` |
| `verify_node_integrity(env: &Env, record_id: u64, max_depth: u32)` | `VerificationResult` |
| `set_origin_contract(env: &Env, record_id: u64, contract_id: String)` | — |
| `get_origin_contract(env: &Env, record_id: u64)` | `Option<String>` |
| `prune_summarise(env: &Env, record_id: u64, depth: u32)` | `Option<LineageSummary>` |

### `src/meta_tx.rs`

| Function | Returns |
|---|---|
| `build_grant_message( env: &Env, patient_pubkey: &BytesN<32>, grantee_id: &BytesN<32>, level: u32, expires_at: u64, nonce: u64, )` | `Bytes` |
| `verify_meta_signature( env: &Env, public_key: &BytesN<32>, message: &Bytes, signature: &BytesN<64>, )` | — |

### `src/metering.rs`

| Function | Returns |
|---|---|
| `load(env: &Env)` | `Self` |
| `configure(env: &Env, address: Option<Address>)` | — |
| `is_configured(&self)` | `bool` |
| `record(&self, env: &Env, tenant: &Address, op_type: MeteringOpType)` | — |

### `src/migration.rs`

| Function | Returns |
|---|---|
| `load_registry(env: &Env)` | `Vec<Migration>` |
| `save_registry(env: &Env, registry: &Vec<Migration>)` | — |
| `register_migration(env: &Env, migration: Migration)` | `Result<(), MigrationError>` |
| `stored_version(env: &Env)` | `SchemaVersion` |
| `set_stored_version(env: &Env, version: SchemaVersion)` | — |
| `migrate_forward( env: &Env, record: &mut Map<Symbol, Bytes>, current_ver: SchemaVersion, target_ver: SchemaVersion, )` | `Result<SchemaVersion, MigrationError>` |
| `migrate_rollback( env: &Env, record: &mut Map<Symbol, Bytes>, current_ver: SchemaVersion, target_ver: SchemaVersion, )` | `Result<SchemaVersion, MigrationError>` |
| `dry_run_migration( env: &Env, record: &Map<Symbol, Bytes>, current_ver: SchemaVersion, target_ver: SchemaVersion, )` | `Result<SchemaVersion, MigrationError>` |
| `lazy_read( env: &Env, record: &mut Map<Symbol, Bytes>, record_ver: SchemaVersion, )` | `Result<SchemaVersion, MigrationError>` |
| `lazy_write( env: &Env, record: &mut Map<Symbol, Bytes>, record_ver: SchemaVersion, )` | `Result<SchemaVersion, MigrationError>` |
| `set_canary( env: &Env, percentage: u32, new_version: SchemaVersion, )` | `Result<(), MigrationError>` |
| `resolve_version_for_caller(env: &Env, caller: &Address)` | `SchemaVersion` |
| `initialize_default_migrations(env: &Env)` | — |

### `src/multisig.rs`

| Function | Returns |
|---|---|
| `configure(env: &Env, signers: Vec<Address>, threshold: u32)` | `Result<(), MultisigError>` |
| `get_config(env: &Env)` | `Option<MultisigConfig>` |
| `is_legacy_admin_allowed(env: &Env)` | `bool` |
| `propose( env: &Env, proposer: &Address, action: Symbol, data_hash: BytesN<32>, )` | `Result<u64, MultisigError>` |
| `approve(env: &Env, approver: &Address, proposal_id: u64)` | `Result<(), MultisigError>` |
| `is_executable(env: &Env, proposal_id: u64)` | `bool` |
| `mark_executed(env: &Env, proposal_id: u64)` | `Result<(), MultisigError>` |
| `get_proposal(env: &Env, proposal_id: u64)` | `Option<Proposal>` |
| `is_level3_authorized(env: &Env, proposal_id: Option<u64>)` | `bool` |

### `src/nonce.rs`

| Function | Returns |
|---|---|
| `current_nonce(env: &Env, sender: &Address)` | `u64` |
| `get_and_increment_nonce(env: &Env, sender: &Address)` | `Result<u64, CommonError>` |
| `validate_and_increment_nonce( env: &Env, sender: &Address, provided: u64, )` | `Result<(), CommonError>` |

### `src/operational_transform.rs`

| Function | Returns |
|---|---|
| `transform( env: &Env, base_snapshot: &Map<String, String>, local_changes: &Vec<FieldChange>, remote_changes: &Vec<FieldChange>, )` | `TransformOutput` |
| `can_auto_merge( env: &Env, base_snapshot: &Map<String, String>, local: &Vec<FieldChange>, remote: &Vec<FieldChange>, )` | `bool` |
| `apply_merged_changes( env: &Env, snapshot: &Map<String, String>, merged: &Vec<FieldChange>, )` | `Map<String, String>` |

### `src/pausable.rs`

| Function | Returns |
|---|---|
| `set_paused(env: &Env, paused: bool)` | — |
| `is_paused(env: &Env)` | `bool` |
| `require_not_paused(env: &Env)` | `Result<(), CommonError>` |
| `pause(env: &Env, caller: &Address)` | — |
| `unpause(env: &Env, caller: &Address)` | — |

### `src/policy_dsl.rs`

| Function | Returns |
|---|---|
| `unrestricted(env: &Env)` | `Self` |
| `is_satisfied(&self, timestamp: u64)` | `bool` |
| `validate(&self, now: u64)` | `bool` |
| `effective_permissions(&self)` | `Option<Vec<String>>` |
| `get_attr(&self, key: &String)` | `Option<String>` |

### `src/policy_engine.rs`

| Function | Returns |
|---|---|
| `store_policy(env: &Env, policy: &PolicyDefinition)` | — |
| `remove_policy(env: &Env, id: &PolicyId)` | — |
| `get_policy(env: &Env, id: &PolicyId)` | `Option<PolicyDefinition>` |
| `list_policies(env: &Env)` | `Vec<PolicyId>` |
| `set_resolution_strategy(env: &Env, strategy: ResolutionStrategy)` | — |
| `get_resolution_strategy(env: &Env)` | `ResolutionStrategy` |
| `evaluate(env: &Env, ctx: &EvalContext)` | `ResolutionResult` |
| `evaluate_cached(env: &Env, ctx: &EvalContext, cache_hint: &String)` | `ResolutionResult` |
| `simulate(env: &Env, ctx: &EvalContext)` | `SimulationResult` |
| `is_backward_compatible(old: &PolicyDefinition, new: &PolicyDefinition)` | `bool` |
| `evaluate_rule(env: &Env, rule: &PolicyRule, ctx: &EvalContext)` | `bool` |

### `src/progressive_auth.rs`

| Function | Returns |
|---|---|
| `rank(&self)` | `u32` |
| `default_policy()` | `ProgressiveAuthPolicy` |
| `level_for_score(score: u32, policy: &ProgressiveAuthPolicy)` | `AuthLevel` |
| `validate_policy(policy: &ProgressiveAuthPolicy)` | `Result<(), ProgressiveAuthError>` |
| `requirements_for_level( level: AuthLevel, policy: &ProgressiveAuthPolicy, )` | `AuthRequirements` |
| `needs_step_up(previous: AuthLevel, current: AuthLevel)` | `bool` |
| `enforce_level( env: &Env, caller: &Address, level: AuthLevel, auth_started_at: u64, proposal_id: Option<u64>, expected_action: Symbol, expected_data_hash: BytesN<32>, zk_verified: bool, policy: &ProgressiveAuthPolicy, )` | `Result<(), ProgressiveAuthError>` |
| `enforce_for_risk( env: &Env, caller: &Address, score: u32, auth_started_at: u64, proposal_id: Option<u64>, expected_action: Symbol, expected_data_hash: BytesN<32>, zk_verified: bool, policy: &ProgressiveAuthPolicy, )` | `Result<AuthLevel, ProgressiveAuthError>` |
| `noop(_env: Env)` | — |

### `src/provenance_graph.rs`

| Function | Returns |
|---|---|
| `trace_ancestors(env: &Env, start_id: u64, max_depth: u32)` | `TraversalResult` |
| `trace_descendants(env: &Env, start_id: u64, max_depth: u32)` | `TraversalResult` |
| `find_origin(env: &Env, start_id: u64)` | `Option<(LineageNode, u32)>` |
| `check_lineage_access( env: &Env, record_id: u64, requester: &Address, max_depth: u32, )` | `(LineageAccessResult, TraversalResult)` |
| `verify_provenance(env: &Env, record_id: u64, max_depth: u32)` | `VerificationResult` |
| `export_dag(env: &Env, record_id: u64, max_depth: u32)` | `ProvenanceExport` |
| `collect_lineage_actors(env: &Env, record_id: u64, max_depth: u32)` | `Vec<Address>` |
| `relationship_kind_label(env: &Env, kind: &RelationshipKind)` | `String` |

### `src/rate_limit.rs`

| Function | Returns |
|---|---|
| `new(max_requests_per_window: u64, window_duration_seconds: u64)` | `Self` |
| `is_enabled(&self)` | `bool` |
| `new(now: u64)` | `Self` |
| `record_hit(&mut self, now: u64, cfg: &RateLimiterConfig)` | `bool` |

### `src/reentrancy_guard.rs`

| Function | Returns |
|---|---|
| `new(env: &'a Env)` | `Self` |

### `src/risk_engine.rs`

| Function | Returns |
|---|---|
| `default_risk_score(input: &OperationRiskInput)` | `u32` |
| `evaluate_risk( env: &Env, input: &OperationRiskInput, scorer: Option<RiskScoringFn>, )` | `RiskAssessment` |
| `noop(_env: Env)` | — |

### `src/session.rs`

| Function | Returns |
|---|---|
| `start_or_refresh_session( env: &Env, user: &Address, max_level: AuthLevel, ttl_seconds: u64, decay_interval_seconds: u64, )` | `AuthSession` |
| `get_session(env: &Env, user: &Address)` | `Option<AuthSession>` |
| `end_session(env: &Env, user: &Address)` | — |
| `effective_level(env: &Env, session: &AuthSession)` | `Option<AuthLevel>` |
| `validate_session_level(env: &Env, user: &Address, required: AuthLevel)` | `bool` |
| `start_emergency_override( env: &Env, user: &Address, reason: String, requested_level: AuthLevel, )` | `EmergencyOverrideLog` |
| `review_emergency_override( env: &Env, override_id: u64, reviewer: &Address, review_notes: String, )` | `Option<EmergencyOverrideLog>` |
| `get_emergency_override(env: &Env, override_id: u64)` | `Option<EmergencyOverrideLog>` |
| `list_pending_emergency_overrides(env: &Env)` | `Vec<u64>` |
| `noop(_env: Env)` | — |

### `src/state_machine.rs`

| Function | Returns |
|---|---|
| `default_state(kind: &EntityKind)` | `LifecycleState` |
| `get_state(env: &Env, machine_id: u32, kind: &EntityKind, entity_id: u64)` | `LifecycleState` |
| `get_transition_log( env: &Env, machine_id: u32, kind: &EntityKind, entity_id: u64, )` | `Vec<TransitionRecord>` |
| `apply_transition( env: &Env, machine_id: u32, kind: &EntityKind, entity_id: u64, to: LifecycleState, ctx: TransitionContext, )` | `Result<TransitionRecord, StateMachineError>` |
| `export_dot(env: &Env, kind: &EntityKind)` | `String` |

### `src/transaction.rs`

| Function | Returns |
|---|---|
| `generate_transaction_id(env: &Env)` | `u64` |
| `is_transaction_expired(env: &Env, log: &TransactionLog)` | `bool` |
| `get_transaction_log(env: &Env, transaction_id: u64)` | `Option<TransactionLog>` |
| `set_transaction_log(env: &Env, log: &TransactionLog)` | — |
| `remove_transaction_log(env: &Env, transaction_id: u64)` | — |
| `get_default_timeout_config(env: &Env)` | `TransactionTimeoutConfig` |

### `src/ttl.rs`

| Function | Returns |
|---|---|
| `extend_instance(env: &Env)` | — |

### `src/upgrade.rs`

| Function | Returns |
|---|---|
| `upgrade_contract( env: &Env, caller: &Address, new_wasm_hash: BytesN<32>, )` | `Result<(), CommonError>` |

### `src/vector_clock.rs`

| Function | Returns |
|---|---|
| `new(env: &Env)` | `Self` |
| `increment(&mut self, env: &Env, node_id: u32)` | `u64` |
| `get(&self, node_id: u32)` | `u64` |
| `merge(&mut self, other: &VectorClock)` | — |
| `compare(&self, other: &VectorClock)` | `ClockOrdering` |
| `dominates(&self, other: &VectorClock)` | `bool` |

### `src/versioned_storage.rs`

| Function | Returns |
|---|---|
| `write_record( env: &Env, record_id: u64, mut data: Map<Symbol, Bytes>, from_ver: SchemaVersion, )` | `Result<(), MigrationError>` |
| `read_record(env: &Env, record_id: u64)` | `Result<Option<VersionedRecord>, MigrationError>` |
| `delete_record(env: &Env, record_id: u64)` | — |
| `bump_global_version(env: &Env)` | — |
| `global_version(env: &Env)` | `SchemaVersion` |

### `src/whitelist.rs`

| Function | Returns |
|---|---|
| `set_whitelist_enabled(env: &Env, enabled: bool)` | — |
| `is_whitelist_enabled(env: &Env)` | `bool` |
| `add_to_whitelist(env: &Env, address: &Address)` | — |
| `remove_from_whitelist(env: &Env, address: &Address)` | — |
| `is_whitelisted(env: &Env, address: &Address)` | `bool` |
| `check_whitelist_access(env: &Env, address: &Address)` | `bool` |

## Error Codes

### `CredentialContractError`

```text
CredentialRevoked = 200
CredentialExpired = 201
CredentialSuspended = 202
CredentialNotFound = 203
SchemaNotFound = 204
NotIssuer = 205
NotHolder = 206
InvalidClaimKey = 207
PredicateFailed = 208
InvalidDisclosureProof = 209
InvalidNonRevocationProof = 210
InvalidPresentationProof = 211
RegistryNotFound = 212
AlreadyRevoked = 213
InvalidParentCredential = 214
DuplicateCredential = 215
DuplicateSchema = 216
SchemaMismatch = 217
InvalidPredicateParams = 218
EmptyBatch = 219
```

### `CommonError`

```text
NotInitialized = 1
AlreadyInitialized = 2
AccessDenied = 10
UserNotFound = 20
RecordNotFound = 21
InvalidInput = 30
InvalidNonce = 31
NonceOverflow = 32
Paused = 40
InvalidChannelState = 50
InvalidSignature = 51
InvalidTransition = 52
ChallengePeriodActive = 53
AlreadySettled = 54
```

### `MigrationError`

```text
VersionTooNew = 1
NoMigrationPath = 2
ValidationFailed = 3
AlreadyMigrated = 4
RollbackUnavailable = 5
BulkNotAllowedInLazyMode = 6
TransformFailed = 7
InvalidCanaryPercentage = 8
```

### `ReentrancyError`

```text
ReentrantCall = 99
```

### `StateMachineError`

```text
InvalidTransition = 1
UnauthorizedRole = 2
TimeConstraintFailed = 3
PrerequisiteFailed = 4
```

## Source

- [`contracts/common/README.md`](../../contracts/common/README.md)
- [`contracts/common/API.md`](../../contracts/common/API.md)
