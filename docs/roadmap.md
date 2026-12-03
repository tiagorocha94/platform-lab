# Roadmap

Each milestone is a GitHub milestone, and each step becomes an issue in this repo. Update [`CONTEXT.md`](../CONTEXT.md) and the [concern catalog](concerns/README.md) as things land.

## How the roadmap works

The order is deliberate (see [ADR-0003](adr/0003-iterative-build-order.md)): nothing is built before there is something that needs it.

1. **Apps first, deliberately naive.** Simple services with ad-hoc logging, health and config, the way they usually start in a company.
2. **Then something to look at.** The observability stack arrives once there are apps producing signals.
3. **Then packages, extracted from observed pain.** Each concern follows the same loop:

   `need → naive version → observed pain → package → adopt in apps → verify in the stack → document the concern`

4. **Then break things on purpose,** and check that the signals tell the truth.

Every milestone lists what it **builds on** (so dependencies between steps are explicit) and what it **unlocks**.

Legend: `[x]` done, `[ ]` open.

---

## M1: Foundation

*Builds on: nothing. Unlocks: everything else.*

- [x] Entrypoint docs: README, CONTEXT, ADR-0001, ADR-0002, concern catalog
- [x] Roadmap and iteration approach (ADR-0003)
- [x] PR template, issue template, CODEOWNERS
- [x] Protect `main` and configure the PR workflow in GitHub
- [x] Create GitHub milestones from this roadmap
- [x] Create GitHub issues for each step (M2 onward)

## M2: Walking skeleton (naive apps)

*Builds on: M1. Unlocks: M3 (something to observe) and every package milestone (something to refactor).*

Create `lab-services` with the smallest realistic setup, using the stdlib only and **no shared packages**. The services are deliberately naive: ad-hoc logging (`log.Printf` or similar), a `/health` that always returns 200, hardcoded config and URLs, no timeouts. That naivety is the baseline later milestones improve on, so it is part of each service step and not a separate one.

- [ ] Create the `lab-services` repo (protected like this one) together with its first service, `orders-api` (name is illustrative): a standalone Go module with in-memory data
- [ ] `edge-api`: public-facing HTTP API that calls `orders-api`
- [ ] Docker Compose to run both services locally with one command
- [ ] **Baseline notes:** write down what is inconsistent or missing between the two services (log shapes, health semantics, config handling, timeouts). These notes are the input to every later milestone.

## M3: Local observability stack

*Builds on: M2 (apps now produce signals). Unlocks: verifying every later milestone.*

- [ ] `local-stack/` in this repo: Loki, Grafana, plus the OpenTelemetry Collector as the single ingestion point
- [ ] Ship the apps' stdout logs into Loki and read them in Grafana. Expect them to be messy: that is the point
- [ ] Provision Grafana datasources as code, one command to start
- [ ] Decide how `local-stack` and `lab-services` share a Docker network (record in a concern doc)
- [ ] Prometheus and Tempo are added to the stack here but stay empty until M8, when apps start emitting metrics and traces
- [ ] Concern docs: log aggregation (first version), plus the baseline observations from M2 as seen in Loki

## M4: Logging package

*Builds on: M2 (duplicated logging), M3 (Loki to verify against). Unlocks: M5 onward, which log through it.*

- [ ] Create `platform-libs` with `go.work`, one module (`log`) and the CI skeleton (`gofmt`, `go vet`, `go test -race`, `govulncheck`, `replace` guard)
- [ ] `log` on top of `log/slog`: standard fields, level policy, redaction of sensitive fields, output destination
- [ ] Correlation ID generation and propagation (HTTP middleware plus context helpers)
- [ ] Tag `log/v0.1.0`, adopt it in both services via PRs that link back to the library PR
- [ ] Verify in Loki: same fields in both services, a request traceable across both by correlation ID
- [ ] Concern docs: logging, correlation (status `implemented`)

## M5: Health package

*Builds on: M4 (the package workflow and logging exist), M2 (naive `/health` is the baseline). Unlocks: M6, M8 (dependency packages implement its interface).*

- [ ] `health` module: liveness vs readiness semantics, a `Checker` interface, aggregation, per-check timeouts
- [ ] Checks that do real work, not a TCP ping: HTTP request to the dependency, dummy lookup
- [ ] "Why it failed" payload: which dependency, which error, how long it took
- [ ] Adopt in both services, with `edge-api` reporting on `orders-api`
- [ ] First manual drill: stop `orders-api`, and see the edge readiness report the cause (automated drills come in M9)
- [ ] Concern docs: liveness vs readiness, dependency health checks

## M6: Config package

*Builds on: M4, M5 (they showed which settings every package needs). Unlocks: M7, M8 (normalized config shapes).*

- [ ] `config` module: load from environment, typed structs, validation at boot, fail fast with clear errors
- [ ] A convention for per-package config structs, so `db` and `httpclient` can embed the same shape
- [ ] Adopt in both services, and remove hardcoded values
- [ ] Concern docs: config structure, config validation at boot

## M7: Dependency packages (`db`, `httpclient`)

*Builds on: M5 (health interface), M6 (config shape), M4 (logging). Unlocks: M8, M9.*

- [ ] Add a real database to `lab-services` (a service starts persisting data), naive first
- [ ] `db`: normalized config, pool settings, timeouts, query logging policy, health check implementing the `health` interface
- [ ] Replace the naive HTTP call between services with `httpclient`: normalized config, timeouts, health check, standard logs
- [ ] Adopt in services, and verify in Loki and via health endpoints
- [ ] Concern docs: DB access, HTTP client, timeouts and deadline propagation

## M8: Metrics and tracing

*Builds on: M3 (Prometheus and Tempo waiting), M7 (packages that can emit metrics and spans in one place). Unlocks: M9 (drills need signals to check).*

- [ ] Decide metrics approach and tracing approach, and update the exception list in ADR-0001
- [ ] Standard metrics from `httpclient`, `db` and an HTTP server middleware (RED), with naming and label rules
- [ ] Trace context propagation across both services, with spans from the same packages
- [ ] Grafana dashboards provisioned as code: service overview, dependency health
- [ ] Alert rules that point at causes, not just symptoms
- [ ] Concern docs: metrics, tracing, dashboards and alerts

## M9: Edge concerns

*Builds on: M7, M8 (instrumented, configurable services). Unlocks: M10.*

One step per concern in `edge-api`, each starting naive and ending with docs and verification:

- [ ] Error response format (for example RFC 9457) shared across services
- [ ] Validation
- [ ] Auth checks and identity propagation downstream
- [ ] Rate limiting
- [ ] Caching (with a cache component added to the setup)
- [ ] Security headers, API versioning

## M10: Failure drills

*Builds on: M5, M7, M8 (health, dependencies and signals exist). Unlocks: M11.*

- [ ] Toxiproxy in the stack
- [ ] Scripted drills: kill the DB, add latency, hang a dependency, return errors
- [ ] For each drill, record the expected signals and verify: health reports why, logs show the cause, the dashboard shows it, the alert fires
- [ ] Fix whatever a drill shows to be missing, and capture it in the concern docs (status `drilled`)

## M11: Production hardening

*Builds on: M10. Picked up one at a time, in whatever order proves most interesting.*

- [ ] Graceful shutdown
- [ ] Retries with backoff, circuit breakers, idempotency
- [ ] Secrets management
- [ ] SLOs and runbooks
- [ ] CI hardening, release process, changelogs, dependency policy
- [ ] Dockerfile and base image standards
- [ ] Load tests
