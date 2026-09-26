# Getting Started

Run the whole system locally with Docker Compose — 12 services, no external dependencies
(embeddings/rerank default to deterministic backends; RAG defaults to a self-contained
extractive provider, so **no API keys are required** for the demo).

## Prerequisites

- Docker + Docker Compose
- (Optional) Go 1.26 to run unit tests on the host
- (Optional) an `ANTHROPIC_API_KEY` to use a real LLM for generation / the LLM judge

## Bring the stack up

```sh
make up          # build images, start everything, register the CDC connector, seed docs
make ps          # container status
make logs        # tail logs
```

On first boot this registers the Debezium connector, which snapshots the seeded `documents`
table through the pipeline into OpenSearch + Qdrant.

## Try it

```sh
# hybrid search (ranked docs)
curl -s localhost:8080/search -H 'content-type: application/json' \
  -d '{"query":"how does reciprocal rank fusion combine bm25 and vector search"}'

# grounded RAG answer with citations + faithfulness
curl -s localhost:8080/ask -H 'content-type: application/json' \
  -d '{"query":"How does Debezium capture changes from PostgreSQL?"}'
```

Multi-tenant / auth mode: set `QUERY_API_KEY`, then send `X-API-Key` and `X-Tenant-ID`
headers (see [[Security-and-Multi-Tenancy]]).

## Prove freshness end-to-end

```sh
make e2e         # writes a unique row, asserts it's searchable within budget,
                 # checks hybrid retrieval + a cited, faithful RAG answer
```

## Ports

| Service | URL |
|---|---|
| Query API | http://localhost:8080 |
| OpenSearch | http://localhost:9200 |
| Qdrant | http://localhost:6333 |
| ML service | http://localhost:8000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Tempo (trace API) | http://localhost:3200 |
| Redpanda admin | http://localhost:9644 |

> If host port 8080 is taken, start with `QUERY_HOST_PORT=18080 make up` and use `:18080`.

## Load & evaluate

```sh
make loadtest-stream RATE=1000 DUR=2m     # sustained write stream
make loadtest-backfill COUNT=1000000      # bulk onboarding
make monitor                              # live lag / freshness p99 / index rate
make eval                                 # retrieval ablation table + faithfulness
```

## Config

All behavior is env-driven; see `.env.example` and the config table in
[[Low-Level-Design]] §13. Key knobs: `LLM_PROVIDER`, `FAITHFULNESS_MODE`, `SEM_CACHE`,
`OTEL_EXPORTER_OTLP_ENDPOINT`, `QUERY_API_KEY`.

## Tear down

```sh
make down
```
