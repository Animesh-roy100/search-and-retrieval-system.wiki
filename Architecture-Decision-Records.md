# Architecture Decision Records

Concise ADRs: the decision, why, alternatives, and consequences. Newest context first.

## ADR-001 — Normalize at the edge to a canonical document

**Decision:** each source has a source-specific connector + normalizer that emits one
canonical doc; everything downstream is source-agnostic.
**Why:** adding a source becomes writing two small components, not editing the core; one
source's bug has a contained blast radius.
**Alternatives:** one big normalizer with per-source branches (poor blast radius, constant
core churn).
**Consequences:** a strict contract (see [[Data-Model-and-Contracts]]); some fields (e.g.
`metadata`) are an escape hatch to stay lossless.

## ADR-002 — Priority tiers (fast/bulk) as separate topics

**Decision:** urgent changes → `docs.fast`, bulk → `docs.bulk`; separate Redpanda topics.
**Why:** physical isolation — a million-doc backfill can't delay an urgent price change.
Borrowed from DoorDash's dual-tier indexing, tuned to a seconds-level SLO (not a 6h batch).
**Alternatives:** one topic + priority field (no physical isolation).
**Consequences:** two consumers with independent flush cadences; slightly more config.

## ADR-003 — OpenSearch is the idempotency version authority; it drives Qdrant

**Decision:** external versioning on all OpenSearch writes (incl. deletes); `Bulk` returns
the applied set; Qdrant is written only for applied docs.
**Why:** an in-memory guard is lost on restart/rebalance, so it can't be the source of
truth. A durable, store-enforced authority makes replays/rebalances safe and keeps the two
stores consistent.
**Alternatives:** in-memory guard only (corrupts on restart); persist the guard in a KV
(more moving parts); dual-write without an authority (stores diverge).
**Consequences:** deletes must be version-carrying; `404`-on-delete tolerated. Proven by
the replay integration test.

## ADR-004 — RRF for fusion; cross-encoder rerank on top-50

**Decision:** Reciprocal Rank Fusion (k=60), then rerank the top-50.
**Why:** RRF needs no score normalization and is robust and cheap; reranking is the biggest
single quality lever but is expensive, so it's bounded to a small candidate set.
**Alternatives:** weighted score blending (fragile normalization); rerank everything (cost).
**Consequences:** the eval harness must justify the rerank lift with numbers.

## ADR-005 — Go owns the write path; Python owns the ML path

**Decision:** Go for ingestion/indexing/query; a Python service for embeddings + rerank,
called over HTTP.
**Why:** Go for throughput and concurrency on the hot path; the ML model ecosystem lives in
Python. A typed RPC boundary keeps them decoupled and independently scalable.
**Consequences:** an extra network hop for ML calls (traced end-to-end); clear ownership.

## ADR-006 — Two-layer, generation-invalidated cache

**Decision:** Redis exact-match + Qdrant semantic cache, both scoped by a per-tenant
generation counter the indexer bumps on write.
**Why:** near-real-time freshness forbids serving stale answers; scanning keys per write is
too expensive. A generation bump makes prior entries unreachable in O(1).
**Alternatives:** TTL-only (serves stale within the TTL window); explicit per-key
invalidation (expensive, racy).
**Consequences:** invalidation is per-tenant (coarse but cheap and always-correct).

## ADR-007 — Faithfulness: lexical default, optional LLM judge

**Decision:** deterministic lexical scoring by default; opt-in LLM judge
(`FAITHFULNESS_MODE=llm`) with lexical fallback.
**Why:** lexical is free/deterministic and correct for the extractive provider; an LLM
judge understands paraphrase but costs a call and needs a key.
**Consequences:** no hard dependency on an API key; the judge is unit-tested via the
dispatcher.

## ADR-008 — Redpanda over Kafka; OpenTelemetry + Tempo for tracing

**Decision:** Redpanda (Kafka API, no JVM/ZooKeeper) as the broker; OTel + Tempo for
tracing and the service graph.
**Why:** simpler ops and Prometheus-native metrics; OTel is vendor-neutral and Tempo
derives a service graph from the same spans.
**Consequences:** standard, portable instrumentation; Tempo runs in the compose stack.

## Deferred / superseded

- Segment-replication index distribution (build-once, replicas pull from S3) — future work.
- In-memory-only idempotency — **superseded** by ADR-003.
- "Semantic cache = Redis" (Rev 2 wording) — **superseded**; semantic cache is Qdrant-backed
  and the Redis layer is exact-match (ADR-006).
