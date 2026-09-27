# Observability

Three signals, wired end-to-end: **metrics** (Prometheus + Grafana), **distributed traces**
(OpenTelemetry → Tempo), and a live **service graph** derived from traces.

## The signature metric: freshness lag

`doc_freshness_lag_seconds{source,tier}` — a histogram of `now − commit_ts`, stamped by the
indexer **at write time**. This is the SLO the whole system is built around: urgent-tier
p99 < 5s. Measuring from the source commit timestamp (not from when the pipeline started
processing) keeps it honest — it includes the pipeline's own latency.

## Metric catalog

| Metric | Type | Labels | Source |
|---|---|---|---|
| `doc_freshness_lag_seconds` | histogram | source, tier | indexer |
| `indexer_bulk_write_seconds` | histogram | sink | indexer |
| `indexer_dlq_events_total` | counter | source, reason | indexer |
| consumer group lag | gauge | topic | Redpanda |
| `search_stage_latency_seconds` | histogram | stage | query |
| `rag_faithfulness_score` | histogram | — | query |
| `cache_hits_total` / `cache_misses_total` | counter | — | query |
| `traces_service_graph_*`, `traces_spanmetrics_*` | (generated) | client, server, service | Tempo |

## Distributed tracing

OpenTelemetry with **W3C tracecontext** propagation. A shared `internal/tracing` package
sets up the OTLP/gRPC exporter and is a **graceful no-op** when `OTEL_EXPORTER_OTLP_ENDPOINT`
is unset (so the stack runs fine without a backend).

- **Read path:** one `/ask` produces a single trace —
  `POST /ask → retrieve → {bm25, embed, vector} → rerank → generate → faithfulness` — that
  crosses into the Python ML service (`embed`, `rerank` become child spans there) because
  the Go `mlclient` uses an `otelhttp` transport that injects the `traceparent`.
- **Write path:** `index.batch → opensearch.bulk · embed · qdrant.write`, with the embed
  call joining the ML service.

The Python ML service uses FastAPI OTel instrumentation to extract the inbound
`traceparent`, so its spans nest under the caller's trace.

## Dashboard & traces (screenshots)

![Retrieval + RAG — Freshness & Quality dashboard](https://raw.githubusercontent.com/Animesh-roy100/search-and-retrieval-system/main/docs/img/grafana-freshness-quality.png)

Freshness-lag p99 (urgent) climbs to ~1 min under a 100 writes/s burst then recovers
(CPU embedding backlog); search-stage latency is dominated by `rerank` (~5s) while
bm25/vector/embed hug the floor; RAG faithfulness (avg) = 1; DLQ events = none.

![Tempo service graph and span metrics](https://raw.githubusercontent.com/Animesh-roy100/search-and-retrieval-system/main/docs/img/grafana-service-graph.png)

The node graph shows the distributed-trace mesh: `user → query → mlservice` (read) and
`indexer → mlservice` (write) converging on the Python ML service. Span metrics:
`POST /rerank` p90 ~2.97s, `POST /embed` ~484ms — inference (rerank) is the bottleneck.

## Service graph (topology from traces)

Tempo's metrics-generator derives `traces_service_graph_*` from spans and remote-writes
them to Prometheus; Grafana renders a **live node graph** — nodes = services, edges = calls
with request rate / latency / error rate. Observed edges: `query → mlservice`,
`indexer → mlservice`.

**View it:** Grafana (`:3000`) → Explore → Tempo → **Service Graph** tab. Or open a trace →
toggle the **Node Graph** view to see a single request's span tree as a graph.

## Collection topology

```
Redpanda /public_metrics ─┐
indexer  /metrics ────────┤
query    /metrics ────────┼─▶ Prometheus ─▶ Grafana
ml       /metrics ────────┘        ▲
query|indexer|ml ─OTLP spans─▶ Tempo ─(service-graph metrics)─┘ ─▶ Grafana
```

Mimir/Cortex + MinIO remain the scale-out option for long-term metric storage.

## Alerts (design)

SLO alert on urgent-tier freshness p99 > 5s; consumer-group lag; DLQ event rate;
faithfulness below threshold. See [[Capacity-and-NFRs]].
