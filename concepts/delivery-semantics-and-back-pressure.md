# Delivery semantics + back pressure

## Delivery semantics
- **At-most-once**: mark done, then send → may lose messages.
- **At-least-once**: send, then mark done → may duplicate. Default for Kafka, SQS, webhooks.
- **"Exactly-once"** = at-least-once + **idempotent consumer** (event_id + unique constraint / upsert) = effectively-once.
- Why retries happen: receiver processed it but the 200 OK was lost/timed out → sender can't tell "never arrived" from "ack lost".
- Damage if not idempotent: double shipment, double credit.

## Back pressure = the slow part tells the fast part to slow down
- **Buffer**: Kafka/queue absorbs spikes (it *absorbs* back pressure, doesn't remove it) → watch consumer lag.
- **Push back**: 429/503 + `Retry-After`, bounded queues.
- **Shed**: drop or postpone low-priority work.
- Never an unbounded in-memory queue.
- Real systems use all three in different places (e.g. Kafka before the indexer · 429 on the public API · pause background re-syncs).

## Sync vs Kafka
- Sync when the caller needs the answer now. Kafka for events, fan-out, spikes.

## Interview lines
- "At-least-once delivery plus idempotent consumers keyed on event_id."
- "Back pressure: buffer, push back with 429, shed low priority — never unbounded queues."
