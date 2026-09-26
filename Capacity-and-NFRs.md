# Capacity & Non-Functional Requirements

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
