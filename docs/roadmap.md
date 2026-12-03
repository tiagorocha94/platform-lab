# Roadmap

Each milestone is a GitHub milestone, and each step below is exactly one issue in this repo. Update [`CONTEXT.md`](../CONTEXT.md) and the [concern catalog](concerns/README.md) as things land.

## How the roadmap works

The order is deliberate (see [ADR-0003](adr/0003-iterative-build-order.md)): nothing is built before there is something that needs it.

1. **Apps first, deliberately naive.** Simple services with ad-hoc logging, health and config, the way they usually start in a company.
2. **Then something to look at.** The observability stack arrives once there are apps producing signals, and grows with the signals they emit.
3. **Then packages, extracted from observed pain.** Each concern follows the same loop:

   `need → naive version → observed pain → package → adopt in apps → verify in the stack → document the concern`

4. **Then break things on purpose,** and check that the signals tell the truth.

Every milestone lists what it **builds on** (so dependencies between steps are explicit) and what it **unlocks**.

### Rules for a step

- **One reviewable change with real content.** No empty scaffolds: a repo, module or container is created together with the first thing that uses it.
- **Nothing is added before something uses it.** Components such as the database, cache, Prometheus, Tempo and Toxiproxy arrive in the step that needs them.
- **Docs ship with the change they describe.** The concern doc (and its status in the catalog) is updated in the same step, so there are no separate "write the docs" steps.
- **Libraries and adoption are separate steps** because they are separate PRs in separate repos: library PR, tag, then consumer PR ([ADR-0002](adr/0002-pr-workflow.md)). Verification belongs to the adoption step.
- **One concern per step.** If a step bundles unrelated concerns, split it.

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
- [ ] Docker Compose, with naive single-stage Dockerfiles, to run both services locally with one command
- [ ] **Baseline notes:** write down what is inconsistent or missing between the two services (log shapes, health semantics, config handling, timeouts). These notes are the input to every later milestone.

## M3: Local observability stack

*Builds on: M2 (apps now produce signals). Unlocks: verifying every later milestone.*

The stack starts with logs only, because logs are all the naive apps emit. Prometheus and Tempo arrive in M8, when something sends them data.

- [ ] `local-stack/` in this repo: Loki, Grafana and the OpenTelemetry Collector as the single ingestion point, started with one command, with the Grafana datasource provisioned as code and a Docker network shared with `lab-services` (record the decision in a concern doc). Verify: Grafana opens and the Loki datasource is healthy
- [ ] Ship the naive apps' stdout logs through the Collector into Loki and read them in Grafana. Expect them to be messy: that is the point. Write the first version of the log aggregation concern doc, including the M2 baseline observations as seen in Loki

## M4: Logging package

*Builds on: M2 (duplicated logging), M3 (Loki to verify against). Unlocks: M5 onward, which log through it.*

- [ ] Create `platform-libs` with its first module, `log`, on top of `log/slog`: standard fields, level policy, redaction of sensitive fields, output destination. The same PR adds CI (`gofmt`, `go vet`, `go test -race`, `govulncheck`, `replace` guard), which then becomes a required status check on `main`
- [ ] Correlation IDs in the `log` module: generation, HTTP middleware and context helpers, integrated with the log fields
- [ ] Tag `log/v0.1.0` and adopt it in both services, with PRs that link back to the library PR. Verify in Loki: same fields in both services, a request traceable across both by correlation ID. Update the logging and correlation concern docs (status `implemented`)

## M5: Health package

*Builds on: M4 (the package workflow and logging exist), M2 (naive `/health` is the baseline). Unlocks: M7 (dependency packages implement its interface).*

- [ ] `health` module: liveness vs readiness semantics, a `Checker` interface, aggregation, per-check timeouts, and a "why it failed" payload (which dependency, which error, how long it took)
- [ ] HTTP dependency check in `health` that does real work: an actual request with a timeout, not a TCP ping
- [ ] Tag `health/v0.1.0` and adopt it in both services, with `edge-api` reporting on `orders-api`. First manual drill: stop `orders-api` and see the edge readiness report the cause (automated drills come in M10). Update the liveness/readiness and dependency health concern docs

## M6: Config package

*Builds on: M4, M5 (their options show which settings every package needs). Unlocks: M7 (normalized config shape).*

- [ ] `config` module: load from environment, typed structs, validation at boot, fail fast with clear errors, plus the shape that package configs follow (derived from what `log` and `health` already need) so `db` and `httpclient` can embed it later
- [ ] Tag `config/v0.1.0` and adopt it in both services for the `log`, `health` and service settings, removing hardcoded values. Update the config structure and validation-at-boot concern docs

## M7: Dependency packages (`db`, `httpclient`)

*Builds on: M5 (health interface), M6 (config shape), M4 (logging). Unlocks: M8, M9.*

- [ ] Add a real database (Postgres) to `orders-api`, naive first: hardcoded DSN, default pool, no timeouts, so the pain is visible
- [ ] `db` package: normalized config (embeds the `config` shape), pool settings, timeouts, query logging policy, and a health check implementing the `health` interface (a dummy query with a timeout)
- [ ] Tag `db/v0.1.0` and adopt it in `orders-api`. Verify: stop the database and see readiness explain why, and check the logs follow the policy. Update the DB access concern doc
- [ ] `httpclient` package: normalized config, timeouts, standard logs, and a health check implementing the `health` interface
- [ ] Tag `httpclient/v0.1.0` and adopt it in `edge-api` in place of the naive call. Verify with a slow and a hanging `orders-api`. Update the HTTP client and timeouts/deadline propagation concern docs

## M8: Metrics and tracing

*Builds on: M3 (the stack to extend), M7 (packages that can emit metrics and spans in one place). Unlocks: M9 (instrumented services) and M10 (drills need signals to check).*

- [ ] `metrics` module: decide the approach (Prometheus client or OpenTelemetry SDK) and record it in ADR-0001's exception list, naming and label-cardinality rules, and an HTTP server middleware emitting RED metrics
- [ ] Add Prometheus to `local-stack`, tag `metrics/v0.1.0` and adopt it in both services. Verify: RED metrics for both services visible in Grafana. Update the metrics concern doc
- [ ] Standard metrics from `httpclient` and `db` (calls, errors, durations, pool state), then release and adopt them
- [ ] `tracing` module: OpenTelemetry SDK (update ADR-0001), W3C trace context propagation, spans from the HTTP middleware, `httpclient` and `db`, and `trace_id` in the `log` fields
- [ ] Add Tempo to `local-stack`, tag and adopt `tracing` in both services. Verify: one trace across both services, and a log line found from its trace ID. Update the tracing concern doc
- [ ] Grafana dashboards provisioned as code: service overview (RED) and dependency health
- [ ] Alert rules provisioned as code that point at causes, not just symptoms. Update the dashboards and alerts concern doc

## M9: Edge concerns

*Builds on: M7, M8 (instrumented, configurable services). Unlocks: M10.*

Each concern is implemented in `edge-api` first, starting naive, and is extracted into `platform-libs` only if a second service needs it. Every step ends with verification and its concern doc.

- [ ] Error response format (RFC 9457) shared across both services, as a small package in `platform-libs`
- [ ] Validation in `edge-api`, with errors reported in the shared format
- [ ] Auth checks in `edge-api` and identity propagation to `orders-api`
- [ ] Rate limiting in `edge-api`
- [ ] Caching in `edge-api`, with a cache component added to the setup
- [ ] Security headers baseline for every HTTP service
- [ ] API versioning strategy and deprecation policy

## M10: Failure drills

*Builds on: M5, M7, M8 (health, dependencies and signals exist). Unlocks: M11.*

Every drill is scripted and repeatable, with its expected signals written down first (health reports why, logs show the cause, the dashboard shows it, the alert fires) and then verified. Gaps a drill exposes are fixed in the same step or recorded as issues, and the concern status moves to `drilled`.

- [ ] Add Toxiproxy to the stack and script the first drill: latency between `edge-api` and `orders-api`
- [ ] Database drills: kill the database, and make it hang
- [ ] Drill for a dependency that returns errors or flaps

## M11: Production hardening

*Builds on: M10. Picked up one at a time, in whatever order proves most interesting.*

- [ ] Graceful shutdown: drain in-flight requests on signal, with readiness failing first
- [ ] Retries with backoff and circuit breakers in `httpclient`, with their state reported through health
- [ ] Idempotency keys for write operations in `edge-api`
- [ ] Secrets management: sourcing, rotation, never in logs
- [ ] SLOs and burn-rate alerts
- [ ] Runbooks for every alert
- [ ] Release process and changelogs
- [ ] Dependency policy: update cadence and vulnerability response
- [ ] Dockerfile and base image standards: multi-stage, non-root, healthcheck
- [ ] Load tests: baselines and what we measure
