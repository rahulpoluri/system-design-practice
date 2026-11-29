# Webhooks

- Client registers a URL; server returns a **shared secret once** (over TLS, API-key auth; rotate if leaked).
- Webhook = plain HTTP POST (≠ WebSocket).
- **Thin event** ("account 123 synced") → client GETs the data with its normal auth.
- Client down → queue + exponential backoff with jitter (~24 h) → DLQ + alert.
- Duplicates → client dedupes on `event_id` (at-least-once).
- Fake POSTs → signature header = **HMAC(secret, timestamp + body)**; the secret itself is never sent. Reject timestamps older than ~5 min (replay).

## Interview lines
- "Thin events, HMAC-signed with a timestamp, retried with backoff to a DLQ, deduped on event_id by the client."
