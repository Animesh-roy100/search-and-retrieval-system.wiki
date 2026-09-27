# Getting Started

Run the whole system locally with Docker Compose — ~13 core services (plus optional LiteLLM/Ollama/TEI), no external dependencies
(embeddings/rerank default to deterministic backends; RAG defaults to a self-contained
extractive provider, so **no API keys are required** for the demo).

## Prerequisites

- Docker + Docker Compose
- (Optional) Go 1.26 to run unit tests on the host
- (Optional) a real LLM — via **LiteLLM**: either **Ollama** (fully local, no key) or a
  cloud provider key (Gemini/OpenAI/Anthropic). See "Use a real LLM" below.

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

## Use a real LLM (optional)

Default RAG is the keyless `extractive` provider. For a real model, use **LiteLLM** (one
interface over all providers). Two options:

**Local, keyless (Ollama)** — no accounts, no quotas:
```sh
docker compose up -d litellm ollama
docker compose exec ollama ollama pull llama3.2:3b
# .env:  LLM_PROVIDER=litellm  LLM_MODEL=local  FAITHFULNESS_MODE=llm  REQUEST_TIMEOUT=180s
docker compose up -d --force-recreate query
```

**Cloud (e.g. Gemini)** — set the key, pick a model name from `deploy/litellm/config.yaml`:
```sh
# .env:  LLM_PROVIDER=litellm  LLM_MODEL=gemini-flash  GEMINI_API_KEY=...
docker compose up -d litellm && docker compose up -d --force-recreate query
```

Optional real embeddings/rerank: build the ML service with `EMBED_BACKEND=auto`
(sentence-transformers), or run **TEI** on amd64 (`TEI_EMBED_URL`/`TEI_RERANK_URL`).

## Deploy on Kubernetes / K3s

A self-contained Helm chart lives in `deploy/helm/` — `helm install` brings the whole
stack up on K3s (with optional LiteLLM/Ollama/TEI/observability toggles). See
`deploy/helm/README.md` for the build-images → install → use flow.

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
