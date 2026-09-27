# Roadmap & Project Plan

## Phased delivery

| Phase | Deliverable | Milestone | Status |
|---|---|---|---|
| 0 | Scaffold + compose | `make up` healthy | ✅ |
| 1 | CDC → Redpanda + normalizer + canonical doc + priority router | event visible ms after write | ✅ |
| 2 | Go indexer (idempotent, DLQ, bulk) | chaos + idempotency tests pass | ✅ |
| 3 | Hybrid retrieval + RRF (source-filterable) | fused results | ✅ |
| 4 | Query planning + rerank + MMR + cache | latency logged | ✅ |
| 5 | Eval harness | nDCG ablation table | ✅ |
| 5.5 | RAG (Level 2) + source-attributed citations | cited + faithful answers | ✅ |
| 6 | Zero-downtime reindex | live model swap | ✅ (design + alias-swap) |
| 7 | Freshness SLO + observability | dashboards + traces + service graph | ✅ |
| 8 | Helm + HPA + load test | autoscale demo @100 QPS | ✅ chart + CPU HPAs (lag-HPA follow-up) |

### Post-v1 hardening (done)

- Durable idempotency (OpenSearch authority) + replay integration test.
- Server-side tenant isolation + optional API-key auth.
- Generation-based cache invalidation + Qdrant semantic cache.
- LLM/lexical faithfulness modes.
- Distributed tracing (Go+Python) + Tempo service graph.
- Concurrent BM25+vector retrieval; per-request deadline; bulk-lane idle-flush fix.
- **Real numbers measured** (real mpnet embeddings + cross-encoder, CPU): see [[Capacity-and-NFRs]].
- **LiteLLM** provider — one interface over all LLM vendors; removed per-vendor clients.
- **Ollama** — fully-local, keyless LLM (verified end-to-end).
- **TEI** — swappable high-throughput inference backend (amd64/GPU).
- **Helm chart** for K3s/Kubernetes (`deploy/helm/`) with HPAs + optional-component toggles.

## Next up (recommended order)

1. **Add the S3 source.** Makes "multi-source" literal (currently Postgres-only): S3 event
   → parse (PDF/HTML→text) → **chunk** → canonical docs. Requires the chunking lifecycle
   (see below).
2. **Rate limiting on `/ask`** — bound LLM cost/DoS.
3. **Lag-based HPA** for the indexer (custom/external metric) — the chart ships CPU-based
   HPAs today; consumer-group lag is the more accurate signal.
4. **Real embeddings on GPU / TEI** to meet the latency+freshness SLOs (the measured
   bottleneck is CPU inference — see [[Capacity-and-NFRs]]).

## Known gaps / to design

- **Chunking lifecycle** (for unstructured sources): size/overlap strategy, and deleting
  **orphaned chunks** when a re-parse yields fewer chunks.
- **Enrichment stage:** content-hash dedup, language detection, PII detection/redaction,
  ACL tags, entity/keyword extraction — cheap enrichers sync, expensive (LLM) ones async
  (two-pass indexing) so they don't blow the freshness SLO.
- **Async/sampled faithfulness** so the judge never rides the hot path.

## v2+ (future work)

- More sources: MongoDB (change streams), SaaS webhooks (Zendesk/Jira/Notion), external
  Kafka mirror.
- **GraphRAG** — a knowledge-graph layer built at enrichment for multi-hop questions
  (additive to BM25+vector, not a replacement).
- **Level-3 agentic retrieval** — adaptive retrieve → judge → re-retrieve loop, MCP tool
  server.
- Segment-replication index distribution (build-once, replicas pull immutable segments).
- Multi-region / active-active HA; productized multi-tenant billing & quota.
- Cross-source near-duplicate collapse.

## Prior art

DoorDash's in-house Lucene search (indexer/searcher/broker split, dual-tier indexing,
Query Understanding & Planning). This system adopts read/write isolation and priority
tiers, and adds **semantic vectors + RAG** with **near-real-time** freshness (no 6h batch).
See [[High-Level-Design]] §11.

**[[Prior-Art-Onyx|Onyx (ex-Danswer)]]** is the closest open-source project by goal — a
full RAG-over-connectors product. It's pull/polling + breadth + product-complete, where
this project is push/CDC + freshness + observability. See [[Prior-Art-Onyx]] for a full
diff and the lessons worth borrowing (split indexing/query model servers, engine-native
hybrid, LiteLLM).
