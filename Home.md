# Near Real-Time Multi-Source Retrieval + RAG System

> A change in any connected source (a DB row, a file, a SaaS record) becomes **searchable
> within seconds**; hybrid retrieval finds the right documents across all sources; and an
> LLM produces a **grounded, cited** answer — with freshness, latency, and quality all
> **measured** per source.

This wiki is the full project documentation: architecture, internals, how to run it, how
it's tested, and where it's going.

---

## What it is (in one paragraph)

PostgreSQL changes are captured via **Debezium CDC** into **Redpanda** (Kafka API),
normalized at the edge into a single **canonical document**, priority-routed onto a **fast**
or **bulk** lane, and indexed by a **Go** service into **OpenSearch** (BM25/lexical) and
**Qdrant** (vector/ANN). A **Go** query service runs **hybrid retrieval** (BM25 + vector
fused with RRF, cross-encoder rerank, MMR), then **grounded RAG** with **Claude** —
inline source-attributed citations and a faithfulness guardrail. A **Python** ML service
owns embeddings + reranking. Everything is observable end-to-end via **OpenTelemetry →
Tempo** (traces + service graph) and **Prometheus + Grafana** (metrics).

## Highlights

- **Near-real-time freshness SLO** — urgent-tier changes queryable in seconds, measured as
  `doc_freshness_lag_seconds{source,tier}` (commit-timestamp → searchable).
- **Durable idempotency** — OpenSearch is the version authority; stale replays/rebalances
  can't corrupt or delete data (proven by an integration test).
- **Two-layer, freshness-safe caching** — Redis exact-match + Qdrant **semantic** cache,
  invalidated by a per-tenant generation counter the indexer bumps on write.
- **Grounded RAG** — citations + a lexical **or** LLM faithfulness judge.
- **Tenant isolation + auth** — server-side `tenant_id` injection + optional API key.
- **Distributed tracing** across Go + Python, plus a live **service graph**.

## Start here

| If you want to… | Read |
|---|---|
| Understand the architecture | [[High-Level-Design]] |
| Dive into internals / schemas / algorithms | [[Low-Level-Design]] |
| Run it locally | [[Getting-Started]] |
| Understand the data contract | [[Data-Model-and-Contracts]] |
| Learn the write path & reliability | [[Write-Path-and-Reliability]] |
| Learn the read path & retrieval | [[Read-Path-and-Retrieval]] |
| Understand caching | [[Caching]] |
| Understand RAG + faithfulness | [[RAG-and-Faithfulness]] |
| Security / multi-tenancy | [[Security-and-Multi-Tenancy]] |
| Metrics, traces, dashboards | [[Observability]] |
| Tests + evaluation harness | [[Testing-and-Evaluation]] |
| Capacity & NFRs | [[Capacity-and-NFRs]] |
| Where it's going | [[Roadmap-and-Project-Plan]] |
| Why decisions were made | [[Architecture-Decision-Records]] |
| How it compares to Onyx | [[Prior-Art-Onyx]] |
| Quick answers / terms | [[FAQ-and-Glossary]] |

## Tech at a glance

Go 1.26 · Python 3 (FastAPI) · Redpanda · Debezium · OpenSearch · Qdrant · Redis ·
LiteLLM (Gemini / OpenAI / Anthropic / Ollama) · TEI · OpenTelemetry · Tempo · Prometheus ·
Grafana · Docker Compose · Helm (K3s).
