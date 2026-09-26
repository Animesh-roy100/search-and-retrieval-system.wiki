# Read Path & Retrieval

**"question → grounded answer"** — hybrid retrieval feeding grounded RAG, degrading
gracefully when any dependency is down.

## Flow

```
query (+ server-injected tenant filter)
  → exact-match cache?  ──hit──▶ return
  → embed query (once)
  → semantic cache?     ──hit──▶ return
  → BM25 ∥ vector (concurrent, filtered)
  → RRF fuse (k=60)
  → fetch top-50 docs
  → cross-encoder rerank
  → MMR diversity + dedup
  → top-k → RAG (generate + faithfulness + cite)
```

## Hybrid retrieval

- **Lexical (OpenSearch BM25)** and **vector (Qdrant ANN)** run **concurrently** — the
  lexical lane needs only the raw query; the vector lane embeds first. Each lane degrades
  independently: BM25-only if embed/Qdrant is down, vector-only if OpenSearch is down.
- **RRF (Reciprocal Rank Fusion, k=60)** merges the two ranked lists — no score
  normalization, robust, cheap: `score(d) += 1/(k + rank + 1)` across lists.
- **Cross-encoder rerank** over the top-50 (Python ML service) — the biggest single quality
  lever; skipped gracefully if the ML service is down (falls back to RRF order).
- **MMR** trades relevance for diversity to dedup near-identical chunks before the LLM.

## Filtering (recall- and isolation-safe)

Filters (`tenant_id`, `source`, `category`, date) are pushed **into both** engines, never
post-filtered — this preserves recall and enforces tenant/source isolation. `tenant_id` is
injected **server-side** from the request identity, so a client can't read across tenants
(see [[Security-and-Multi-Tenancy]]).

## Caching

The query is embedded **once** and the vector is reused for both the semantic-cache lookup
and vector retrieval. Two layers, both freshness-safe via a per-tenant generation counter:

1. **Exact-match (Redis)** — fast path, key = `hash(gen | query | filters)`.
2. **Semantic (Qdrant)** — paraphrase hits above a cosine threshold, scoped by tenant + gen.

See [[Caching]] for details.

## Request budget & degradation

Each request carries a `context.WithTimeout` (default 5s) so the p99 target is enforced,
not aspirational. Degradation matrix:

| Down | Behavior |
|---|---|
| Qdrant | BM25-only (flagged) |
| OpenSearch | vector-only |
| ML service | skip rerank, return RRF order |
| LLM | return retrieved docs, no generated answer |

## Observability

Every stage is a span (`retrieve → bm25 · embed · vector · rerank → generate ·
faithfulness`) and a Prometheus histogram (`search_stage_latency_seconds{stage}`). One
`/ask` is a single distributed trace spanning the query service and the Python ML service.
See [[Observability]].

See [[Low-Level-Design]] §6–7 for algorithms (RRF, MMR) and the RAG contract.
