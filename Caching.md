# Caching

Two layers in front of retrieval + generation, both **freshness-safe** — the central
tension of a near-real-time system is that a cache must never serve an answer that a
just-indexed change has invalidated.

## Layer 1 — exact-match (Redis)

Key = `sha1(gen | normalized_query | sorted_filters)`. Case/whitespace-normalized,
filter-order-independent. Tight client timeouts (dial 200ms / read+write 100ms) so a
degraded Redis fails fast to a miss rather than blowing the latency SLO. Graceful no-op if
Redis is absent.

## Layer 2 — semantic (Qdrant)

A dedicated `answer_cache` collection. On a miss from Layer 1, the query embedding (already
computed for retrieval) is looked up by **nearest-neighbor**; a hit requires cosine ≥
threshold (default `0.95`). On generation, the query vector + answer JSON are stored. This
matches **paraphrases** ("how does CDC work" ≈ "explain change data capture"), which the
exact-match layer misses.

> Paraphrase matching is a property of the **embedding model**. With the default hash
> embedder only near-identical queries match; build the ML service with real embeddings
> (`EMBED_BACKEND=auto`, sentence-transformers) for true paraphrase hits. The cache
> *mechanism* (embed → lookup → threshold → store) is model-independent.

## Freshness invalidation — generation counters

The problem: a cached answer can go stale the instant an urgent doc lands, yet scanning/
deleting cache keys on every write is expensive.

The solution: a **per-tenant generation counter** in Redis (`gen:{tenant}`).

- The **indexer** `INCR`s the tenant's generation on every applied write.
- The **query service** reads the current generation and folds it into both cache layers
  (Redis key includes `gen`; Qdrant entries are filtered by `gen`).

A write therefore makes every prior cache entry for that tenant **unreachable** —
instant, O(1), no key scanning, no stale reads. Old entries age out by TTL.

```
write(tenant 7) ──▶ INCR gen:7  (N → N+1)
ask(tenant 7)   ──▶ key includes gen=N+1 ──▶ prior gen=N entries never matched
```

## Verified behavior

- ask → miss → generate + cache; ask again → **exact hit**.
- insert a doc for the tenant → `gen` bumps → same ask → **miss again** (invalidated).
- wipe only the exact-match keys → same ask → **semantic hit** (`semantic:true`).

## Config

`CACHE_TTL` (default 5m), `SEM_CACHE` (default true), `SEM_CACHE_THRESHOLD` (default 0.95),
`REDIS_ADDR` (both query and indexer — the indexer needs it to bump generations).

## Trade-offs & notes

- Generation is **per-tenant**, so a write for tenant A never invalidates tenant B's cache.
- Coarser than per-document invalidation, but far cheaper and always-correct (never stale).
- The semantic cache reuses the same Qdrant + embedding infra — no new dependency.
