# Security & Multi-Tenancy

## Tenant isolation (enforced, not just designed)

`tenant_id` is a first-class field on the [[Data-Model-and-Contracts|canonical doc]] and a
keyword in both stores. The isolation boundary is enforced **server-side** in the query
service:

- The tenant is resolved from a **trusted request identity** (`X-Tenant-ID`, gated by auth
  below) — **never** from the client-supplied filter body.
- It is **force-injected** into the filter set and pushed into both OpenSearch and Qdrant
  queries. A client cannot read across tenants by omitting or forging `tenant_id`.
- The tenant is part of the **cache key** and the **semantic-cache scope**, so cached
  answers never leak across tenants.

```
request → authTenant() → tenant := trusted header (not body)
        → scopeFilters(filters, tenant)  // overwrites any client tenant_id
        → OpenSearch + Qdrant queries filtered by tenant_id
```

## Authentication

Optional API key (`QUERY_API_KEY`):

- **Set:** requests must present `X-API-Key` (or `Authorization: Bearer <key>`) **and** a
  non-empty `X-Tenant-ID`. Missing/invalid → `401`. Tenant is mandatory in this mode, so a
  request can never be un-scoped.
- **Unset (dev):** open mode; tenant optional. The service logs a clear warning that
  isolation is not enforced.

This is intentionally simple (shared key + trusted tenant header) — the seam is where a
real deployment slots a JWT/OIDC middleware that derives `tenant_id` from verified claims.

## Cost / abuse surface

`/ask` calls a (potentially paid) LLM, so it's a cost and DoS surface. Mitigations present
/ recommended:

- Per-request **deadline** (`REQUEST_TIMEOUT`, default 5s) bounds work per call.
- Auth gate (above) keeps it non-public.
- **Recommended next:** a rate limiter / concurrency cap in front of `/ask` (see
  [[Roadmap-and-Project-Plan]]).

## Secrets

LLM provider keys (read by the LiteLLM container, not the app) and any store credentials
come from the environment (Docker/K8s secrets in real deployments — the Helm chart uses a
`llm-keys` Secret); nothing is baked into images. Use Ollama for a fully-local, keyless
deployment. The distroless Go images run as non-root.

## Data handling notes (roadmap)

PII detection/redaction at the **enrichment** stage (before text leaves your boundary to
the LLM) and per-source ACL tags are designed as enrichment steps; see
[[Roadmap-and-Project-Plan]]. Not in v1.

## What's explicitly out of scope (v1)

Multi-region / active-active HA; full multi-tenant SaaS billing & quota; per-document ACLs.
Isolation is enforced; productized tenancy is future work.
