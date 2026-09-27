# FAQ & Glossary

## FAQ

**Is this production-ready?**
The architecture is production-shaped and the reliability/security/observability
fundamentals are implemented and tested. Before a real launch you'd still want: the
chunking lifecycle for unstructured sources, async/sampled faithfulness, rate limiting,
multi-region HA, and productized tenancy. See [[Roadmap-and-Project-Plan]].

**Why not use a graph database instead of OpenSearch?**
They solve different problems. OpenSearch does BM25 **ranked text retrieval**; a graph DB
does **relationship traversal**. For NL question-answering you want ranking, so OpenSearch
stays. If you later need multi-hop reasoning, **add** a knowledge-graph layer (GraphRAG)
alongside — don't replace the lexical retriever.

**Do I need API keys to run it?**
No. Embeddings/rerank default to deterministic backends and RAG defaults to a self-contained
extractive provider. For a real LLM, use **LiteLLM** — either **Ollama** (fully local, no
key, no quotas) or a cloud key (Gemini/OpenAI/Anthropic): `LLM_PROVIDER=litellm` +
`LLM_MODEL=<local|gemini-flash|...>`.

**How is "near real-time" measured?**
`doc_freshness_lag_seconds{source,tier}` = `now − commit_ts` at index time. Urgent-tier
target: p99 < 5s. See [[Observability]].

**What makes replays/rebalances safe?**
OpenSearch is the version authority (external versioning on all writes incl. deletes);
Qdrant is driven off the applied set. Proven by an integration test. See
[[Write-Path-and-Reliability]].

**Why is the semantic cache not matching paraphrases in the demo?**
The default hash embedder doesn't capture meaning; only near-identical queries match. Build
the ML service with real embeddings (`EMBED_BACKEND=auto`) for true paraphrase hits. The
cache mechanism is model-independent. See [[Caching]].

**Who would use a system like this?**
Enterprise internal search / knowledge (Glean/Elastic/Vectara space), support/help-desk
RAG, e-commerce/marketplace search (catalog freshness), and regulated verticals that need
citations + provenance.

## Glossary

- **BM25** — Okapi BM25, the standard lexical (keyword) ranking function; OpenSearch's
  default text scoring.
- **ANN** — Approximate Nearest Neighbor search over vectors; Qdrant.
- **RRF** — Reciprocal Rank Fusion; merges ranked lists via `1/(k+rank+1)`, k=60.
- **MMR** — Maximal Marginal Relevance; re-ranks for relevance **and** diversity.
- **Cross-encoder rerank** — a model that scores (query, doc) pairs jointly; higher quality
  than the first-stage retrievers, used only on the top-50.
- **CDC** — Change Data Capture; here, Debezium tailing the Postgres write-ahead log.
- **WAL** — Write-Ahead Log; Postgres's durability journal that CDC reads.
- **LSN** — Log Sequence Number; a monotonic Postgres WAL position, used as `version`.
- **Canonical doc** — the single normalized shape every source maps to.
- **Tier** — `urgent` (fast lane) vs `bulk`; priority-tiered freshness.
- **Freshness lag** — time from a source commit to the change being searchable.
- **Idempotency version authority** — OpenSearch external versioning; the durable arbiter
  of which write wins.
- **Generation counter** — per-tenant integer bumped on write; folded into cache keys for
  O(1) invalidation.
- **Faithfulness** — fraction of an answer's claims supported by the retrieved sources.
- **RAG (Level 2 / 3)** — Retrieval-Augmented Generation; L2 = grounded single-shot,
  L3 = agentic retrieve→judge→re-retrieve.
- **OTLP / traceparent** — OpenTelemetry's wire protocol / W3C trace-context header that
  stitches spans across services.
- **Service graph** — a topology of service-to-service calls derived from trace spans.
