# events Contract API Reference

## Contract Purpose

Publishes, indexes, and replays contract events with schemas, subscriptions, and consumer groups.

## Public Functions

The interface below is taken from `contracts/events/src`.

### `src/lib.rs`

| Function | Returns |
|---|---|
| `initialize(env: Env, admin: Address)` | `Result<(), EventError>` |
| `is_initialized(env: Env)` | `bool` |
| `get_admin(env: Env)` | `Result<Address, EventError>` |
| `publish_event( env: Env, caller: Address, topic: String, schema_version: u32, payload_hash: String, patient: Option<Address>, )` | `Result<u64, EventError>` |
| `get_event(env: Env, event_id: u64)` | `Result<EventEnvelope, EventError>` |
| `get_lamport_clock(env: Env)` | `Result<u64, EventError>` |
| `get_event_count(env: Env)` | `Result<u64, EventError>` |
| `register_schema( env: Env, caller: Address, topic: String, version: u32, schema_hash: String, )` | `Result<(), EventError>` |
| `get_schema(env: Env, topic: String, version: u32)` | `Result<String, EventError>` |
| `get_latest_schema_version(env: Env, topic: String)` | `Result<u32, EventError>` |
| `subscribe( env: Env, subscriber: Address, topic_pattern: String, )` | `Result<u64, EventError>` |
| `unsubscribe( env: Env, subscriber: Address, subscription_id: u64, )` | `Result<(), EventError>` |
| `get_subscriptions( env: Env, subscriber: Address, )` | `Result<Vec<subscription::Subscription>, EventError>` |
| `create_consumer_group( env: Env, caller: Address, group_name: String, topic_pattern: String, members: Vec<Address>, )` | `Result<u64, EventError>` |
| `get_consumer_group( env: Env, group_id: u64, )` | `Result<subscription::ConsumerGroup, EventError>` |
| `ack_event( env: Env, consumer: Address, group_id: u64, event_id: u64, )` | `Result<(), EventError>` |
| `register_webhook( env: Env, caller: Address, topic_pattern: String, url_hash: String, )` | `Result<u64, EventError>` |
| `remove_webhook(env: Env, caller: Address, webhook_id: u64)` | `Result<(), EventError>` |
| `replay_events( env: Env, from_event_id: u64, limit: u32, )` | `Result<Vec<EventEnvelope>, EventError>` |
| `replay_topic_events( env: Env, topic: String, from_event_id: u64, limit: u32, )` | `Result<Vec<EventEnvelope>, EventError>` |
| `create_checkpoint(env: Env, caller: Address)` | `Result<u64, EventError>` |
| `get_checkpoint(env: Env, checkpoint_id: u64)` | `Result<u64, EventError>` |
| `compact_topic(env: Env, caller: Address, topic: String)` | `Result<u32, EventError>` |
| `push_dead_letter( env: Env, caller: Address, event_id: u64, subscriber: Address, reason: String, )` | `Result<(), EventError>` |
| `get_dead_letters(env: Env)` | `Result<Vec<replay::DeadLetterEntry>, EventError>` |
| `retry_dead_letter( env: Env, caller: Address, dead_letter_index: u32, )` | `Result<(), EventError>` |
| `set_dlq_capacity(env: Env, caller: Address, capacity: u32)` | `Result<(), EventError>` |
| `get_dlq_capacity(env: Env)` | `Result<u32, EventError>` |
| `register_source(env: Env, caller: Address, source: Address)` | `Result<(), EventError>` |
| `is_registered_source(env: Env, source: Address)` | `bool` |

## Source

- [`contracts/events/README.md`](../../contracts/events/README.md)
- [`contracts/events/API.md`](../../contracts/events/API.md)
