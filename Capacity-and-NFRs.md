# Capacity & Non-Functional Requirements

## Measured (single-node, CPU, real models)

From a local docker-compose run with `all-mpnet-base-v2` embeddings + a
`ms-marco-MiniLM-L-6-v2` cross-encoder (CPU) and an LLM (Gemini via LiteLLM) for generation/judge:

| Metric | Value | Note |
|---|---|---|
| Sustained ingest | **101 writes/s** for 2m (12,350 writes) | pipeline keeps up; work queues at the embedder |
| BM25 stage p99 | **72 ms** | plumbing is fast |
| Vector (Qdrant) stage p99 | **25 ms** | |
| Query-embed stage p99 | **~1.0 s** | CPU mpnet |
| Cross-encoder rerank p99 (top-50) | **~4.9 s** | dominates search latency |
| End-to-end `/search` p50 / p99 | **2.5 s / 3.3 s** | rerank-bound |
| Freshness p99 (urgent) @ 100 writes/s | **~57 s** | embedding-backlog; drains to 0 at rest |
| Semantic quality (paraphrase vs unrelated cosine) | **0.90 vs 0.03** | mpnet |
| RAG faithfulness (LLM judge, grounded answer) | **1.0** | Gemini + Ollama both verified |

**The honest bottleneck:** with real models on **CPU** the system is **inference-bound**,
not pipeline-bound. Query embedding (~1 s) and the cross-encoder rerank (~4.9 s) dominate;
at 100 writes/s the CPU embedder can't keep pace, an indexing backlog forms (consumer lag
peaked ~4.4k) and urgent freshness degrades to ~57 s, then drains to 0 once load stops.
With the deterministic backends (sub-ms), the same 100 writes/s holds urgent freshness p99
in the low seconds and `/search` under a second. Mitigations: GPU inference, more indexer
replicas (partition-parallel), larger embed batches, rerank fewer candidates / smaller
model, async faithfulness — exactly the levers in the bottleneck analysis below.

## Measured on K3s (Helm deploy, deterministic backends)

A separate run on a **real single-node K3s cluster** (Helm chart, sharing the node with 21
other pods; hash embeddings + lexical rerank + extractive RAG — i.e. **no model inference**):

| Metric | Value | Note |
|---|---|---|
| Sustained ingest | **101 writes/s** (12,350 writes / 2m) | full load flowed through |
| Docs indexed | **10,058** in OpenSearch **and** Qdrant | both stores consistent under load |
| Freshness urgent p50 / p95 / **p99** | **0.80s / 1.78s / 1.96s** | **meets the < 5s SLO** ✅ |
| Freshness bulk p99 | 4.93s | batched lane |
| `/search` p50 / p99 | **42ms / 80ms** | no cross-encoder in this config |

**Why this matters (the contrast):** the local run above hit ~57s freshness / 2.5s search
because of **CPU model inference** (mpnet + cross-encoder). This K3s run, with the
deterministic backends, shows the **pipeline itself keeps up at 100 QPS and meets the
freshness SLO** — proving the earlier bottleneck was *inference, not the pipeline*. Both
data points together: with fast inference (GPU/TEI) the whole system meets its SLOs; the
CDC → normalize → index → both-stores path is not the limit. Idempotency + consistency also
held under load (10,058 docs identical across both stores).

## NFR targets

| NFR | Target | How measured |
|---|---|---|
| Freshness lag (urgent tier) | p99 < 5s @ 100 QPS writes | `doc_freshness_lag_seconds{tier="urgent"}` |
| Freshness lag (bulk tier) | best-effort, tracked | same, bulk lane |
| Consumer lag | seconds (not minutes) @ 100 QPS | Redpanda consumer-group lag |
| Search latency | hybrid + rerank p99 < ~2s | `search_stage_latency_seconds` / trace span timing |
| Retrieval quality | nDCG@10 improves with rerank | offline eval ablation |
| Answer quality | faithfulness > 0.9 | lexical / LLM judge |
| Availability | degrade gracefully (BM25-only if vector down, etc.) | chaos tests + degradation matrix |
| Reindex | zero query downtime | alias-swap test |

## Bottlenecks & mitigations

```
Write load ↑ → first bottleneck: embedding + indexer throughput
   mitigation: partitioned consumers · bulk writes · priority tiers · HPA on consumer-group lag

Read load ↑ → first bottleneck: OpenSearch query
   mitigation: shards/replicas · exact + semantic cache · rerank only top-50

Answer load ↑ → bottleneck: LLM latency/cost
   mitigation: haiku for simple queries · cache · async/sampled faithfulness judging
```

**Expected N / operator response** (Capacity discipline):

- **Write path:** designed for ~100 QPS urgent writes with p99 freshness < 5s. First
  bottleneck is embedding throughput (each upsert embeds). Response: scale indexer replicas
  (`make scale-indexer N=…`); partitions parallelize by `doc_id`. Watch consumer-group lag;
  HPA on lag.
- **Read path:** rerank is the dominant cost; it's bounded to top-50. Cache hit-rate is the
  key lever. Response: add OpenSearch replicas; tune cache TTL / semantic threshold.
- **Answer path:** LLM latency/cost dominates. Response: route simple queries to a cheap
  model; make the faithfulness judge async/sampled.

## Scaling model

- **Indexer** — horizontally scalable; Redpanda partitions (keyed by `doc_id`) split work.
  Correctness under rebalance is guaranteed by the OpenSearch version authority (the
  in-memory guard is only an optimization) — see [[Write-Path-and-Reliability]].
- **Query / ML** — stateless; scale on latency / CPU. `model_version` in the Qdrant payload
  enables online embedding-model cutovers.
- **Stores** — OpenSearch shards/replicas; Qdrant scales with collection sharding.

## Deployment topology (production)

Kubernetes namespaces: `ingest` (Debezium, normalizers), `data` (Redpanda), `search`
(OpenSearch, Qdrant, Redis), `app` (indexer/ML/query with HPA), `observability`
(Prometheus, Tempo, Grafana, Alertmanager). Helm charts + HPA (indexer on lag, ML on CPU,
query on latency). See [[High-Level-Design]] §10.
