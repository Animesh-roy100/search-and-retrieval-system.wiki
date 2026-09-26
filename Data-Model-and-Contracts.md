# Data Model & Contracts

The whole system hinges on **one contract**: every source normalizes to a single
**canonical document** before it hits the broker. Downstream code (indexer, stores,
retrieval, RAG) never learns there was more than one source. This is what makes the system
multi-source without conditional logic sprinkled through the core.

## Canonical document

Emitted by every normalizer to Redpanda:

```json
{
  "source": "postgres",
  "source_id": "documents:42",
  "doc_id": "postgres:documents:42",
  "tenant_id": 7,
  "op": "upsert",
  "tier": "urgent",
  "version": 3,
  "commit_ts": "2026-09-15T10:00:00Z",
  "title": "...",
  "body": "...",
  "chunk_id": 0,
  "metadata": { "category": "infra", "url": "...", "author": "..." }
}
```

| Field | Meaning | Why it matters |
|---|---|---|
| `source` | provenance + filterable facet | citations show origin; queries can scope by source |
| `doc_id` | `"{source}:{native_id}[:chunk]"` | globally unique, deterministic → no cross-source collisions, enables idempotency |
| `tenant_id` | owning tenant | isolation boundary + cache scope |
| `op` | `upsert` \| `delete` | delete produces a tombstone in both stores |
| `tier` | `urgent` → `docs.fast`, `bulk` → `docs.bulk` | freshness vs cost |
| `version` | **per-source monotonic** (LSN / ETag / resume-token / `updated_at`) | the idempotency key; never compared across sources |
| `commit_ts` | per-source freshness clock (when the source committed) | freshness lag = `now − commit_ts` at index time |
| `chunk_id` | for unstructured sources split into chunks | chunk-level identity |

### The three rules that make it work

1. **Namespaced, deterministic `doc_id`.** The same source change always yields the same
   id → the pipeline can dedupe and overwrite idempotently.
2. **Per-source `version`.** Two sources' versions (an LSN vs an ETag) are never orderable
   against each other — they only ever guard the *same* `doc_id`, which belongs to exactly
   one source.
3. **Source-captured `commit_ts`.** Freshness is measured from when the *source* committed,
   not when the pipeline processed it — so the SLO is honest.

## Per-source change capture & versioning

| Source | Change mechanism | `version` | `tier` rule |
|---|---|---|---|
| PostgreSQL | Debezium (logical WAL) | LSN | stock/price/delete → urgent; else bulk |
| S3 / files (v2) | bucket event → SQS, or poll | object-version / ETag | new/changed file → bulk (parse cost); deletes → urgent |
| MongoDB (v2) | change stream | resume token | app-defined |
| SaaS API (v2) | webhook / poll `updated_since` | `updated_at` | webhook → urgent; poll → bulk |

## Storage schemas

**OpenSearch (`documents`)** — lexical/BM25:
`doc_id` (keyword), `source` (keyword), `tenant_id` (keyword), `title` (text), `body`
(text), `category` (keyword), `version` (long), `commit_ts` (date). Writes use
`version_type=external` with `version` (see [[Write-Path-and-Reliability]]).

**Qdrant (`documents`)** — semantic/ANN: 768-d cosine vector; payload `{ doc_id, source,
tenant_id, category, version, model_version, commit_ts }`. Point id =
`UUIDv5(NameSpaceDNS, doc_id)` (via `google/uuid`) → deterministic overwrite.

**Qdrant (`answer_cache`)** — semantic answer cache; payload `{ tenant_id, gen,
answer_json }` (see [[Caching]]).

## RAG response schema

```json
{
  "answer": "Debezium reads the WAL [doc_1] and Redpanda buffers it [doc_2].",
  "citations": [
    { "marker": "doc_1", "doc_id": "postgres:documents:42", "source": "postgres", "score": 0.91 }
  ],
  "faithfulness": 1.0,
  "unsupported": null,
  "model": "extractive-v1",
  "latency_ms": 240,
  "cached": false,
  "semantic": false
}
```

See [[Low-Level-Design]] §2 for full mappings and the entity-relationship diagram.
