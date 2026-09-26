# Write Path & Reliability

**"change → searchable"**, multi-source and priority-tiered, engineered so that crashes,
consumer-group rebalances, and DLQ replays never corrupt or lose data.

## Flow

```
source → CDC/connector → normalizer → priority router → Redpanda (fast|bulk)
       → Go indexer (idempotent, batched) → OpenSearch + Qdrant
```

1. **Connector** detects a change (Debezium tails the Postgres WAL).
2. **Normalizer** (the only source-aware code) builds the [[Data-Model-and-Contracts|canonical doc]] and classifies its tier.
3. **Priority router** drops it on `docs.fast` (urgent) or `docs.bulk` (batched). Separate topics = physical isolation: a million-file bulk backfill cannot delay an urgent price change.
4. **Indexer** consumes both lanes (own flush cadence each), embeds upserts via the ML service, and bulk-writes both stores.

## Idempotency — OpenSearch is the version authority

Correctness must **not** depend on in-process memory (it's lost on restart/rebalance). Two layers:

- **In-memory guard (optimization only):** skips obviously stale in-flight docs to avoid wasted embeds.
- **OpenSearch (durable authority):** every write uses `version_type=external`, **including deletes**. Stale writes are rejected with `409`. `Bulk` returns the **set of doc_ids actually applied**, and **Qdrant is written only for that set** — so the two stores stay consistent even when the guard map is empty.

```
_bulk item outcomes:
  upsert: 2xx = applied · 409 = stale (skip) · other ≥400 = hard error (retry batch)
  delete: 2xx = applied · 404 = already-absent (safe, applied) · 409 = stale (skip)
```

Why external-versioned **deletes** matter: a replayed old delete (e.g. from the DLQ replay
CLI) must not remove a doc that has since been re-created at a higher version.

## Delivery & ordering guarantees

| Concern | Mechanism |
|---|---|
| Per-doc ordering | Redpanda key = `doc_id` → same partition |
| At-least-once | commit offsets only after a successful bulk write |
| Idempotent apply | OpenSearch external-version authority + deterministic ids; Qdrant driven off the applied set |
| Stale-delete safety | deletes are external-versioned → replayed old delete can't remove a newer doc |
| Poison events | DLQ topic after N retries; benign `404`-on-delete tolerated (won't poison the batch) |
| Idle-lane flush | each poll is bounded to the flush interval → a quiet lane's buffered batch is never stranded |
| Backpressure | bounded channel; pause fetch when sinks are slow |
| Tier isolation | separate topics; fast lane never blocked by bulk backlog |

## Dead-letter queue & replay

Transient errors retry N times; permanent errors (bad schema) or exhausted retries go to
`docs.dlq` with `{ original doc, source, error, retry count, first-seen ts, offset }`. An
operator replay CLI re-injects (filterable by source/error). Because idempotency is
enforced at the store, **replays are safe** even if they re-deliver stale versions.

## Zero-downtime reindex (alias swap)

Build a `documents_v2` index/collection with a new mapping or embedding model, backfill +
dual-write live docs, then atomically move the OpenSearch alias / switch the Qdrant query
collection. Queries never stop; `v1` retires after a soak. `model_version` in the Qdrant
payload enables the cutover.

## Cache invalidation on write

On each applied write the indexer bumps a **per-tenant generation counter** in Redis; the
query service folds that generation into cache keys, so any indexed change instantly
orphans that tenant's cached answers. See [[Caching]].

## Proof: replay-safety integration test

`internal/opensearch` (build tag `integration`) indexes a doc at v3, then replays a stale
v2 upsert and a stale v1 delete — both rejected, doc stays v3 — then a v4 delete applies.
Run: `OPENSEARCH_URL=… go test -tags integration ./internal/opensearch/ -run Replay`.

## Failure modes

| Failure | Behavior |
|---|---|
| Indexer crash | resume from committed offset; idempotent re-apply |
| Poison event | DLQ + alert; pipeline continues |
| One connector down | other sources keep flowing (isolated normalizers) |
| Bulk backlog | fast lane unaffected (separate topic) |
| Qdrant write fails | batch not committed → retried; OpenSearch stays authoritative |

See [[Low-Level-Design]] §4–5 for the state machines and pseudo-code.
