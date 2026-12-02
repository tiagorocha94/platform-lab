# Concern catalog

Every cross-cutting concern we want to address, with its status. Each concern gets its own doc in this folder once we start working on it (decisions, rationale, "what not to do", and links to the implementing packages and PRs).

**Status:** `todo` → `designing` → `implemented` → `drilled` (verified by deliberately breaking things).

## Observability

| Concern | Key questions | Status |
|---|---|---|
| Logging | Which package, which fields, where logs go, formats, levels policy, what never to log (PII, secrets) | todo |
| Correlation and trace propagation | Request IDs, `traceparent`, propagation across HTTP and background work | todo |
| Metrics | Naming, label cardinality, RED/USE metrics, exposition format | todo |
| Tracing | Span conventions, sampling, exporter | todo |
| Dashboards and alerts | Grafana provisioning, SLOs, alert rules that point at causes | todo |
| Log aggregation | Where to read logs (Loki), retention, query conventions | todo |

## Health and lifecycle

| Concern | Key questions | Status |
|---|---|---|
| Liveness vs readiness | What each endpoint means, what must never be in liveness | todo |
| Dependency health checks | Real work (HTTP request, dummy DB query), timeouts, "why it failed" payload | todo |
| Startup ordering and readiness gating | When is a service allowed to take traffic | todo |
| Graceful shutdown | Draining, in-flight requests, signals, deadlines | todo |
| Config validation at boot | Fail fast, clear errors, no silent defaults | todo |

## Resilience

| Concern | Key questions | Status |
|---|---|---|
| Timeouts, budgets and deadlines | Per-hop timeouts, deadline propagation through `context` | todo |
| Retries and backoff | What is safe to retry, jitter, retry budgets | todo |
| Circuit breakers and bulkheads | When to open, how to report state | todo |
| Idempotency | Keys, safe replays | todo |
| Fault injection and failure drills | Toxiproxy scenarios, expected signals per failure | todo |

## API and edge

| Concern | Key questions | Status |
|---|---|---|
| Error response format | Shape (for example RFC 9457), error codes, mapping from internal errors | todo |
| Auth checks | Token validation, propagation of identity downstream | todo |
| Rate limiting | Algorithm, keys, headers, behavior behind multiple instances | todo |
| Validation | Where it lives, how errors are reported | todo |
| Caching | What to cache, invalidation, stampede protection | todo |
| API versioning | Strategy and deprecation policy | todo |
| Security headers | Baseline set for every HTTP service | todo |

## Data and configuration

| Concern | Key questions | Status |
|---|---|---|
| Config structure | Normalized shape across packages, env vs file, precedence | todo |
| Secrets management | Sourcing, rotation, never in logs or repos | todo |
| DB access | Pool settings, timeouts, health integration, query logging policy | todo |
| HTTP client | Timeouts, transport tuning, retries, instrumentation | todo |
| Migrations | Tooling, safety rules, rollback | todo |

## Delivery and operations

| Concern | Key questions | Status |
|---|---|---|
| CI | Format, vet, race tests, vulnerability scan, `replace` guard | todo |
| Versioning and releases | Module tags, changelogs, conventional commits | todo |
| Dockerfiles and base images | Multi-stage, non-root, minimal images, healthcheck | todo |
| Dependency policy | Stdlib-first, update cadence, vulnerability response | todo |
| Load testing | Baselines, what we measure | todo |
| Runbooks | What an on-call person needs per alert | todo |
