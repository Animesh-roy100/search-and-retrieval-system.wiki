# Testing & Evaluation

Correctness is proven at three levels: **unit** (pure logic), **integration** (against real
stores), and **end-to-end** (the full running stack) — plus a **quality** evaluation harness.

## Unit tests (`go test ./...`)

Fast, no external dependencies. Cover the pure logic where bugs hide:

- `contract` — canonical-doc validation, deterministic `doc_id`, stable `PointID` (UUIDv5).
- `idempotency` — the version guard (apply-if-newer, commit-advances-only).
- `retrieve` — RRF fusion (scoring, deterministic tie-break), MMR, cosine.
- `normalizer` — Debezium envelope → canonical doc, op mapping, tier classification.
- `rag` — lexical faithfulness (catches hallucination); the LLM-judge **dispatcher**
  (uses judge in `llm` mode, falls back to lexical on error, ignores judge in `lexical`).
- `cache` — key stability + filter-order independence; **generation** changes the key.

## Integration test (real stores)

`internal/opensearch` (build tag `integration`) — the **replay-safety** proof:

```sh
OPENSEARCH_URL=http://localhost:9200 go test -tags integration ./internal/opensearch/ -run Replay
```

Indexes a doc at v3, then replays a **stale v2 upsert** and a **stale v1 delete** — asserts
both are rejected and the doc stays v3 — then a v4 delete applies. This is the guarantee
that makes DLQ replay and consumer rebalances safe (see [[Write-Path-and-Reliability]]).

## End-to-end (`make e2e`)

Against the live compose stack:

1. **Freshness** — insert a unique row, assert it becomes searchable within budget.
2. **Hybrid retrieval** — a relevant query returns the right docs.
3. **RAG** — the answer is cited (`[doc_1]`) and faithful (≥ 0.9).

## Load testing

```sh
make loadtest-stream RATE=1000 DUR=2m     # sustained write stream
make loadtest-backfill COUNT=1000000      # bulk onboarding
make monitor                              # live lag / freshness p99 / index rate
make scale-indexer N=4                    # horizontal indexer scale (partition-parallel)
```

These drive the [[Capacity-and-NFRs|capacity]] story: the first write-path bottleneck is
embedding/indexer throughput, mitigated by partitioned consumers + bulk writes + tiers +
HPA on consumer-group lag.

## Evaluation harness (`make eval`)

Python harness over a golden set (queries + relevance labels):

- **Retrieval ablation:** BM25 → +vector → +RRF → +rerank, scored by **nDCG@10, MRR,
  Recall@100** — quantifies what each stage buys (especially the rerank lift).
- **RAG eval:** faithfulness + citation accuracy.

Output is an ablation table intended to be **CI-gated** (regressions fail the build).

## Measured numbers (real models, single-node CPU)

See [[Capacity-and-NFRs]] for the full table. Highlights from a local run with
`all-mpnet-base-v2` + `ms-marco-MiniLM-L-6-v2` (CPU) and an LLM via LiteLLM:

- **Embedding quality:** paraphrase cosine **0.90** vs unrelated **0.03**; semantic cache
  cross-paraphrase **hit @ 0.91** (threshold 0.88), unrelated → miss.
- **RAG:** grounded, cited answer with **LLM-judged faithfulness 1.0** (verified via Gemini and via local Ollama through LiteLLM).
- **Latency:** BM25 p99 72 ms, vector 25 ms, embed ~1.0 s, cross-encoder rerank ~4.9 s;
  end-to-end `/search` p50 2.5 s / p99 3.3 s (rerank-bound on CPU).
- **Throughput:** sustained 101 writes/s; at that rate CPU embedding backlogs and urgent
  freshness p99 rises to ~57 s (drains to 0 at rest) — the inference-bound bottleneck.

**Ablation caveat:** on the bundled 8-query golden set the small, uniform corpus lets
**BM25 already reach nDCG@10 = 1.0**, so there's no headroom to show a rerank lift. A
meaningful ablation needs a larger labeled corpus (e.g. a BEIR slice); the harness +
metrics are ready for it.

The takeaway an interviewer wants: the pipeline is fast and correct; the limit is model
inference on CPU, and the mitigations (GPU, replica scaling, batch, smaller reranker) are
identified and quantified — "I built *and measured* a system."
