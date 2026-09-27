# Prior Art: Onyx (formerly Danswer)

[Onyx](https://github.com/onyx-dot-app/onyx) is the closest open-source project to this
one's *goal* — connect data sources, index into a hybrid keyword + vector store, and
answer questions with a grounded LLM. It's a mature, MIT-licensed product with 50+
connectors and a full UI. This page compares the two honestly, so the design choices
here are understood **in contrast** to a battle-tested reference — not in a vacuum.

**TL;DR:** the goal overlaps, but the architectures sit at different points in the design
space. **Onyx is pull / scheduled-polling, breadth-first, product-complete. This project
is push / streaming-CDC, freshness-first, with first-class observability and an explicit,
measurable retrieval + faithfulness pipeline.**

---

## Side-by-side

| Dimension | **Onyx** | **This project** |
|---|---|---|
| Maturity / purpose | Mature open-source **product** (ex-Danswer) | Focused **engineering build** of the core |
| Ingestion model | **Scheduled connector polling** (Celery Beat ~15s checks) | **Streaming CDC** (Debezium WAL → Redpanda) |
| Freshness | Minutes (poll interval + sync) | **Seconds**, with a per-source+tier freshness **SLO** + priority lanes |
| Broker / streaming | **No Kafka** — Redis coordinates Celery queues | **Redpanda** (Kafka API) + fast/bulk topics |
| Search engine | **Vespa** (hybrid dense+BM25 **in-engine**) + OpenSearch full-text | **OpenSearch** (BM25) + **Qdrant** (vector), separate |
| Fusion | Engine-native (Vespa) | **App-side RRF** (Go) + MMR |
| Reranking | Post-retrieval via a dedicated **inference model server** | Cross-encoder via ML service (Python, or TEI) |
| Embedding at scale | **Separate indexing model server** (no query contention) | Single ML service (indexer + query share) |
| LLM integration | **LiteLLM** → all providers | Extractive default + Anthropic + Gemini providers |
| Faithfulness / citations | Not a prominent documented subsystem | Explicit **lexical + optional LLM-judge** + cited answers |
| Caching | Redis (Celery broker + ephemeral) | **Two-layer** (Redis exact + Qdrant semantic) + **generation invalidation** |
| Multi-tenancy | EE: **Postgres schema-per-tenant** + DynamicTenantScheduler | Single DB, **server-side `tenant_id` filter** + API key |
| Observability | Monitoring worker (Celery/memory); **no distributed tracing** | **OpenTelemetry tracing + Tempo service graph** |
| Languages | **Python** (FastAPI, SQLAlchemy) + Next.js | **Go** (write+read paths) + **Python** (ML) |
| Connectors / sources | **50+** (Slack, Drive, Confluence, Jira, GitHub…) | **1** implemented (Postgres); multi-source designed |
| Product surface | UI, SSO/OIDC/SAML, RBAC, SCIM, bots, MCP, agentic RAG | API only (`/search`, `/ask`) |
| Stack | Postgres 15, Vespa 8.6, OpenSearch 3.4, Redis 7.4, 8 Celery workers, MinIO | Postgres 16, OpenSearch 2.17, Qdrant 1.19, Redpanda, Redis, Prometheus/Grafana/Tempo |

## The core difference

- **Onyx = pull / batch.** Connectors *poll* sources on a schedule; freshness is minutes;
  scaling is Celery worker count. Optimized for **breadth** (many sources) and **product
  completeness** (UI, auth, permissions synced from source ACLs).
- **This project = push / streaming.** CDC *pushes* row changes; freshness is seconds with
  an explicit SLO and priority tiers. Optimized for **near-real-time pipeline reliability**
  (idempotency, DLQ + replay, backpressure) and **observability**.

Neither is "better" — they're different trade-offs. Onyx's polling model is the right call
when you're integrating 50 heterogeneous SaaS APIs (most of which only expose polling
anyway). CDC is the right call when the source *can* stream and seconds-level freshness is
the requirement.

## What Onyx does better (be honest)

- **Breadth** — 50+ connectors vs. one CDC source here.
- **Product polish** — UI, SSO/RBAC/SCIM, Slack/Discord bots, agentic RAG, MCP.
- **Fewer moving parts for hybrid** — one Vespa doing in-engine hybrid vs. two stores +
  app-side fusion.
- **Document-level permissions** synced from each source (real enterprise requirement).
- **Battle-tested** at real scale with real users.

## What this project does that Onyx does not

- **Near-real-time CDC freshness** with a measured per-source + tier **SLO** (polling can't
  hit seconds).
- **Distributed tracing + a live service graph** — you can *see* the request mesh
  (`user → query → mlservice`, `indexer → mlservice`). Onyx has monitoring but no tracing.
- **Explicit, inspectable RRF / MMR / faithfulness stages** — Onyx hides fusion inside
  Vespa and doesn't document a faithfulness subsystem.
- **Generation-based, freshness-safe semantic answer cache** — a write instantly orphans a
  tenant's cached answers.

## Lessons to borrow (future work)

1. **Split indexing vs. query model servers.** Onyx runs two so bulk embedding never starves
   query-time inference — a cheap win that pairs naturally with the fast/bulk tiers here.
2. **Engine-native hybrid (Vespa).** Validates the "consolidate to one engine" alternative
   ([[Architecture-Decision-Records|ADR]] discussion) — fewer moving parts, at the cost of
   two specialized engines.
3. **LiteLLM** for LLM provider abstraction — one interface for all providers instead of a
   hand-written provider per vendor. **✅ Adopted** — this project now uses LiteLLM (with a
   local Ollama option) and removed its per-vendor clients.
4. **Connector framework + document-level ACL sync** — the reference model if this project
   ever grows breadth.

## Takeaway

This project is **not** a reimplementation of Onyx; it's a **different point in the design
space** that overlaps in goal. The contrast — *pull/breadth/product* vs.
*push/freshness/observability* — is itself the useful systems-design lesson.

**Sources:** [Onyx architecture docs](https://onyx-dot-app-onyx.mintlify.app/architecture) ·
[Onyx GitHub](https://github.com/onyx-dot-app/onyx). Details reflect the Onyx docs as of
this writing; verify against the live docs, which evolve.

See also: [[High-Level-Design]] · [[Architecture-Decision-Records]] · [[Roadmap-and-Project-Plan]]
