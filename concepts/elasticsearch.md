# Search / Elasticsearch

## Why not `LIKE '%rewe%'`?
- Leading wildcard → full table scan (a B-tree only helps prefixes). No typos, no ranking.

## Inverted index
- word → list of documents containing it (like a book index).
- **Analyzer** at index AND query time: tokenize, lowercase, stem, drop stop words.
- **Fuzzy** = terms within 1–2 edits. **BM25** ranking = term frequency + rarity + doc length.
- Aggregations for facets/stats. Cluster = primary shards + replica shards.

## Place in the architecture
- **Not the source of truth**; near-real-time (~1 s refresh).
- Sync: Postgres write + **outbox** row (or **CDC**: Debezium reads WAL → Kafka) → indexer worker → ES.
- Small scale: start with Postgres full-text search (`tsvector` + GIN = an inverted index).

## Multi-tenant safety
- `bool` query: `must` (fuzzy, scored) + `filter` (exact keyword, cached).
- Tenant/customer filter injected **server-side** from the API key/session, never from the request. Or routing / index per customer / document-level security.

## Interview lines
- "LIKE with a leading wildcard is a full scan; ES uses an inverted index with analyzers, fuzzy matching and BM25."
- "Postgres stays the source of truth; outbox or CDC feeds an indexer; the customer filter is added server-side."
