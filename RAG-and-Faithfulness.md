# RAG & Faithfulness

Grounded generation (RAG **Level 2**): the LLM answers **strictly from retrieved
documents**, with inline source-attributed citations and a faithfulness guardrail.

## Generation

The top-k reranked docs (k≈5–8) are assembled into a numbered context and sent to the LLM
under a strict grounding contract:

```
SYSTEM: Answer ONLY using the numbered sources. Cite each claim as [doc_N].
        If the sources do not contain the answer, reply "Not found in sources."
        Do not use outside knowledge. Do not guess.
USER:   Sources:
        [doc_1] (source=postgres) {chunk_1}
        [doc_2] (source=confluence) {chunk_2}
        Question: {query}
```

**Providers** (pluggable behind one interface):

- **`extractive` (default)** — a deterministic, self-contained grounded generator that
  selects the most query-relevant source sentences verbatim with citations. Faithful by
  construction; lets the full RAG path (prompt → answer → citations → faithfulness) run and
  be tested with **no API key**.
- **`anthropic`** — real Claude generation (`LLM_PROVIDER=anthropic` + `ANTHROPIC_API_KEY`).
  Model routing: `claude-haiku-4-5` for simple, `claude-opus-4-8` for complex synthesis.

Citations map `[doc_N]` markers back to `{doc_id, source, score}` — provenance travels
through to the client.

## Faithfulness guardrail (`FAITHFULNESS_MODE`)

Answers below the threshold (default `0.9`) are flagged for regenerate/abstain. Two
strategies behind one `ScoreFaithfulness` entry point:

| Mode | How | When |
|---|---|---|
| `lexical` (default) | per-sentence content-token overlap with sources; `score = supported/total` | deterministic, zero-cost; correct calibration for the **extractive** provider (verbatim answers) |
| `llm` | the provider's `JudgeFaithfulness` asks the LLM to score grounding, returning `{score, unsupported[]}` | understands paraphrase/entailment; correct for a **generative** answer. **Falls back to lexical on any error.** |

> Why two modes: the lexical check under-scores a paraphrasing LLM answer (low token
> overlap ≠ unfaithful). The LLM judge fixes that but costs a call and needs a key — hence
> it's opt-in with a safe fallback. The dispatcher + fallback is unit-tested; the live judge
> needs `LLM_PROVIDER=anthropic` + a key.

## Response

```json
{
  "answer": "Debezium reads the WAL [doc_1] ...",
  "citations": [{ "marker": "doc_1", "doc_id": "postgres:documents:42", "source": "postgres", "score": 0.91 }],
  "faithfulness": 1.0,
  "unsupported": null,
  "model": "extractive-v1"
}
```

## Evaluation

Retrieval quality (nDCG@10, MRR, Recall@100) and answer quality (faithfulness, citation
accuracy) are measured by the eval harness against a golden set, producing an ablation
table (BM25 → +vector → +RRF → +rerank). See [[Testing-and-Evaluation]].

## Future work

Level-3 **agentic retrieval** (retrieve → judge → re-retrieve loop, MCP tool server) — see
[[Roadmap-and-Project-Plan]].
