# compliance public interface

Enforces HIPAA, GDPR, BAA, and retention rules for healthcare data.

This file lists the public functions found in `contracts/compliance/src` at the current revision. Signatures come directly from the source files.

## `src/access_control.rs`

| Function | Returns |
|---|---|
| `new()` | `Self` |
| `check(&self, role: &Role, permission: &str)` | `bool` |
| `role_to_policy_attr(role: &Role)` | `&'static str` |
| `with_verdict(mut self, verdict: bool)` | `Self` |
| `check_with_policy(&self, role: &Role, permission: &str)` | `bool` |

## `src/audit.rs`

| Function | Returns |
|---|---|
| `new(search_key: SearchKey)` | `Self` |
| `record( &mut self, timestamp: u64, actor: &str, action: &str, target: &str, result: &str, )` | `u64` |
| `record_with_keywords( &mut self, timestamp: u64, actor: &str, action: &str, target: &str, result: &str, extra_keywords: &[&str], )` | `u64` |
| `get_entry(&self, sequence: u64)` | `Result<&LogEntry, AuditError>` |
| `query_range(&self, from: u64, to: u64)` | `Vec<&LogEntry>` |
| `len(&self)` | `u64` |
| `is_empty(&self)` | `bool` |
| `current_root(&self)` | `MerkleRoot` |
| `publish_root(&mut self, published_at: u64)` | `MerkleRoot` |
| `checkpoints(&self)` | `&[RootCheckpoint]` |
| `inclusion_proof(&self, sequence: u64)` | `Result<InclusionProof, AuditError>` |
| `verify_chain(&self, from_seq: u64, to_seq: u64)` | `Result<(), AuditError>` |
| `search(&self, keyword: &str)` | `Vec<u64>` |
| `record(&mut self, actor: &str, action: &str, target: &str, now: u64)` | — |
| `query(&self)` | `&[LogEntry]` |
| `log_verdict( log: &mut ComplianceAuditLog, ctx: &crate::rules_engine::OperationContext, verdict: &crate::rules_engine::ComplianceVerdict, )` | `u64` |

## `src/baa.rs`

| Function | Returns |
|---|---|
| `default_template()` | `Self` |

## `src/breach_detector.rs`

| Function | Returns |
|---|---|
| `new()` | `Self` |
| `with_config(config: BreachDetectorConfig)` | `Self` |
| `record_event(&mut self, event: AccessEvent)` | `Vec<BreachAlert>` |
| `alerts(&self)` | `&[BreachAlert]` |
| `unacknowledged_alerts(&self)` | `Vec<&BreachAlert>` |
| `acknowledge_alert(&mut self, alert_id: u64)` | `bool` |
| `alerts_by_severity(&self, severity: AlertSeverity)` | `Vec<&BreachAlert>` |

## `src/gdpr.rs`

| Function | Returns |
|---|---|
| `register_gdpr_rules(engine: &mut crate::rules_engine::RulesEngine)` | — |
| `new(data_subject: String, data_targets: Vec<String>, now: u64)` | `Self` |
| `is_overdue(&self, now: u64)` | `bool` |
| `mark_completed(&mut self)` | — |
| `new()` | `Self` |
| `submit_request(&mut self, data_subject: String, data_targets: Vec<String>, now: u64)` | — |
| `overdue_requests(&self, now: u64)` | `Vec<&ErasureRequest>` |
| `pending_requests(&self)` | `Vec<&ErasureRequest>` |
| `complete_request(&mut self, data_subject: &str)` | `bool` |

## `src/hipaa.rs`

| Function | Returns |
|---|---|
| `register_hipaa_rules(engine: &mut crate::rules_engine::RulesEngine)` | — |

## `src/retention.rs`

| Function | Returns |
|---|---|
| `new(now: u64)` | `Self` |
| `add_policy(&mut self, id: &str, seconds: u64)` | — |
| `should_purge(&self, created: u64, policy_id: &str, now: u64)` | `bool` |

## `src/rules_engine.rs`

| Function | Returns |
|---|---|
| `new()` | `Self` |
| `register_rule(&mut self, rule: ComplianceRule)` | — |
| `evaluate(&mut self, ctx: &OperationContext)` | `ComplianceVerdict` |
| `generate_report( &self, period_start: u64, period_end: u64, now: u64, jurisdiction: Jurisdiction, )` | `ComplianceReport` |
| `rule_count(&self)` | `usize` |
| `clear_history(&mut self)` | — |

## Related documents

- [`README.md`](README.md)
- [`docs/api/compliance.md`](../../docs/api/compliance.md)
