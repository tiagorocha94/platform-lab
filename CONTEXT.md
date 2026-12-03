# CONTEXT

Read this at the start of every working session. Keep it up to date: if you add a repo, a concern, an ADR or a rule, update this file in the same PR.

## Purpose

`platform-lab` is a personal lab to design, test and iterate on **cross-cutting technical concerns** for service-oriented systems, the things that are usually duplicated, inconsistent or deprioritized inside a company: logging (what, where, which fields, what never to log), health and liveness checks, config structure, HTTP and DB client behavior, observability, resilience, and production-readiness practices.

The components themselves (an edge API, downstream services, etc.) are **not the point**. They exist to emulate a real-world setup so the concerns can be exercised realistically.

## Working rules

1. **Language and dependencies:** Go. Prefer the standard library. Add a third-party dependency only when the benefit clearly outweighs a custom implementation, and record it in ADR-0001's exception list.
2. **Never push to `main`.** Work on a branch, open a PR, squash-merge.
3. **Link related PRs across repos** using the `owner/repo#N` form in the PR's "Related PRs" section, and state which must merge first.
4. **Plan first for non-small tasks:** break the work into steps/tasks and do it step by step, not all at once.
5. **Conventional commits:** `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
6. **Document decisions:** new architectural choice → ADR in `docs/adr/`. New or changed concern → update `docs/concerns/`.
7. **Keep this file current:** repo index, concern checklist status and rules.

## Repo index

| Repo | Role | Status |
|---|---|---|
| [tiagorocha94/platform-lab](https://github.com/tiagorocha94/platform-lab) | Entrypoint: docs, ADRs, concern catalog, local observability stack | active |
| tiagorocha94/lab-services | Emulated architecture: edge API plus downstream services, later with DB, cache and fault injection. Created in M2 as naive apps | planned (M2) |
| tiagorocha94/platform-libs | Go multi-module repo with reusable packages: `log`, `health`, `config`, `db`, `httpclient`. Created in M4, extracted from patterns observed in `lab-services` | planned (M4) |

## Where things are

- Plan (milestones M1 to M11): [`docs/roadmap.md`](docs/roadmap.md)
- Concern catalog and status: [`docs/concerns/README.md`](docs/concerns/README.md)
- Decisions: [`docs/adr/`](docs/adr/)

## Current focus

M1: foundation (this repo's docs, workflow and concern catalog). Next is M2, the naive apps in `lab-services`. See the [roadmap](docs/roadmap.md) and [ADR-0003](docs/adr/0003-iterative-build-order.md) for why the order is apps, then stack, then packages.
