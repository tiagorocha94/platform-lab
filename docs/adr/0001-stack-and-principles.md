# ADR-0001: Stack and principles

- **Status:** accepted
- **Date:** 2026-12-02

## Context

The lab exists to explore cross-cutting concerns with realistic setups. We need a stack that keeps the focus on those concerns instead of framework churn, and a clear rule for when a dependency is justified.

## Decision

- **Language:** Go. Pin the Go version in each module's `go.mod` and keep it aligned across repos.
- **Stdlib first.** Use `log/slog`, `net/http`, `database/sql`, `context`, `encoding/json`, `net/http/httptest` and friends by default. A third-party dependency is accepted only when the benefit clearly outweighs a custom implementation.
- **Module paths:** `github.com/tiagorocha94/<repo>/<module>`, for example `github.com/tiagorocha94/platform-libs/log`.
- **Packages are consumed as versioned modules.** Modules in `platform-libs` are tagged independently (`log/v0.1.0`). Locally we iterate with `go.work`; `replace` directives must not reach `main`.
- **Interfaces over implementations.** Packages expose small interfaces (for example a health check) so that each dependency package can ship its own implementation.

## Known exceptions

Dependencies accepted up front, each with its reason. Adding to this list requires a PR that updates this ADR.

| Area | Choice | Why stdlib is not enough |
|---|---|---|
| Metrics | `prometheus/client_golang`, or the OpenTelemetry SDK exporting via the collector | `expvar` is not Prometheus-compatible. Hand-writing the exposition format is a distraction from the actual concerns. Final pick is made when the metrics concern is tackled. |
| Tracing | OpenTelemetry SDK | Context propagation formats and exporters are not worth reimplementing. |
| DB driver | A driver such as `pgx` (stdlib mode) or `lib/pq`, behind `database/sql` | A driver is unavoidable. Keeping `database/sql` as the interface keeps the `db` package portable. |
| Fault injection | Toxiproxy as a container | Infrastructure, not a code dependency. |

## Consequences

- Packages stay small and portable, and the rule is settled up front instead of argued case by case.
- Some things are written by hand that a library would give for free (routing helpers, validation). That is accepted, since understanding the concern is the point.
- Dependency exceptions are visible in one place.

## Alternatives considered

- **Framework-heavy stack** (web frameworks, ORM, logging libraries): faster to start, but hides the concerns we want to study and bakes in vendor choices.
- **Multi-language setup:** realistic for companies, but it splits attention. It can be revisited later.
