# platform-lab

A lab for **technical and cross-cutting concerns** that companies usually duplicate, normalize badly, or never get time to address: logging, health checks, configuration, observability, resilience, and so on.

This is not a product. The goal is to emulate a realistic microservice setup where these concerns are solved once, in reusable packages, and then exercised, broken on purpose, and refined.

This repository is the **entrypoint**: it holds the documentation, decisions, and architecture that tie every other repository together.

## Start here

| Document | Purpose |
|---|---|
| [`CONTEXT.md`](CONTEXT.md) | Project purpose, working rules and repo index. Read this first (humans and AI agents alike). |
| [`docs/roadmap.md`](docs/roadmap.md) | The milestone plan (M1 to M11). |
| [`docs/concerns/`](docs/concerns/README.md) | Catalog of cross-cutting concerns, with a decision doc per concern. |
| [`docs/adr/`](docs/adr/) | Architecture decision records. |

## Repositories

| Repo | Role | Status |
|---|---|---|
| [`platform-lab`](https://github.com/tiagorocha94/platform-lab) | Entrypoint: docs, ADRs, concern catalog, local observability stack | active |
| `lab-services` | Emulated architecture: edge API plus downstream services, starting naive | planned (M2) |
| `platform-libs` | Reusable Go packages (multi-module): `log`, `health`, `config`, `db`, `httpclient` | planned (M4) |

The authoritative index lives in [`CONTEXT.md`](CONTEXT.md).

## Principles

- **Go, stdlib first.** Third-party dependencies only when the benefit clearly outweighs a custom implementation, and every exception is recorded in [ADR-0001](docs/adr/0001-stack-and-principles.md).
- **Apps first, then the stack, then packages.** Packages are extracted from observed problems, not designed in a vacuum ([ADR-0003](docs/adr/0003-iterative-build-order.md)).
- **Decisions are written down.** If we argue about it twice, it gets an ADR or a concern doc.
- **Everything goes through a PR.** See [ADR-0002](docs/adr/0002-pr-workflow.md).
- **Failure is a feature.** Dependencies are broken on purpose to verify that health checks, logs and alerts tell the truth.
