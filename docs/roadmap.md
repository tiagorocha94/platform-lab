# Roadmap

Each phase is a GitHub milestone, and each step becomes an issue in this repo. Work one phase at a time, and update [`CONTEXT.md`](../CONTEXT.md) and the [concern catalog](concerns/README.md) as things land.

## Phase 1: Foundation

- [ ] Entrypoint docs: README, CONTEXT, ADR-0001, ADR-0002, concern catalog (this scaffold)
- [ ] Protect `main` and configure PR workflow in GitHub
- [ ] Create milestones and issues from this roadmap
- [ ] Create the Claude Project, with `CONTEXT.md` and the concern catalog as knowledge

## Phase 2: Local observability stack

- [ ] `local-stack/` docker-compose: OpenTelemetry Collector, Prometheus, Grafana, Loki, Tempo
- [ ] Grafana provisioned with datasources, one command to start
- [ ] Document the stack in `docs/concerns/` (log aggregation, dashboards)

## Phase 3: First packages (`platform-libs`)

- [ ] Repo with `go.work` and CI skeleton
- [ ] `log`: standard fields, correlation IDs, redaction, output destination, level policy
- [ ] `health`: liveness vs readiness, dependency check interface, timeouts, "why it failed" payload

## Phase 4: Dependency packages

- [ ] `config`: normalized config structs, validation at boot
- [ ] `db`: normalized config, pool settings, health check implementing the `health` interface, standard logs and metrics
- [ ] `httpclient`: normalized config, timeouts, retries, health check, instrumentation

## Phase 5: Emulated services (`lab-services`)

- [ ] Edge API: auth, rate limiting, validation, caching
- [ ] Two or three downstream services
- [ ] Database and cache
- [ ] Everything wired to the packages and running in the local stack

## Phase 6: Failure drills

- [ ] Toxiproxy in the stack
- [ ] Drills: kill the DB, add latency, hang a dependency, return errors
- [ ] For each drill, verify the health endpoint reports why, logs show the cause, and Grafana alerts fire

## Phase 7: Production hardening

Picked up one at a time, in whatever order proves most interesting:

- [ ] Graceful shutdown
- [ ] Retries, circuit breakers, idempotency
- [ ] Secrets and config management
- [ ] Tracing and RED metrics
- [ ] SLOs and alerts, runbooks
- [ ] CI hardening, versioning, dependency scanning
- [ ] Security headers, load tests
