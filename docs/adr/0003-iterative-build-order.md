# ADR-0003: Iterative build order (apps, then stack, then packages)

- **Status:** accepted
- **Date:** 2026-12-02

## Context

The lab has three kinds of things to build: reusable packages, emulated applications and an observability stack. Building any of them first, in isolation, has a cost:

- An observability stack with nothing running on it has nothing to display, and its dashboards would be guesses.
- Packages designed before any application needs them tend to be shaped by assumptions instead of by observed duplication and inconsistency, which is the exact problem the lab studies.

## Decision

Build in this order, and let each step be justified by the previous one:

1. **Naive apps first.** Small stdlib-only services with ad-hoc logging, health and config, mirroring how services usually start.
2. **Observability stack next,** once the apps produce signals to look at.
3. **Packages extracted from observed pain.** Every concern follows the loop: need, naive version, observed pain, package, adoption in the apps, verification in the stack, concern doc.
4. **Failure drills** once health, dependencies and signals exist, to check that the signals tell the truth.

Each roadmap milestone states what it builds on and what it unlocks, so the links between steps stay explicit. Components that a milestone does not yet need (a database, a cache, Prometheus, Tempo, Toxiproxy) are added in the step that needs them, not earlier. Every step is one reviewable change with real content (no empty scaffolds), and the docs for a change ship in the same step. The full rules are in the [roadmap](../roadmap.md).

## Consequences

- Every package has a documented origin: a visible problem in the apps.
- Early milestones look unpolished by design. The naive baseline is kept (in notes and history) as the "before" in a before-and-after comparison.
- Some refactoring across repos is expected, which exercises the cross-repo PR workflow from [ADR-0002](0002-pr-workflow.md).
- The observability stack grows with the signals: logs first (M3), then metrics and traces (M8) when the packages emit them. Nothing is deployed in advance and left idle.

## Alternatives considered

- **Packages first:** clean, but designed in a vacuum and untested against real usage.
- **Stack first:** satisfying to start, but nothing to look at and dashboards built on guesses.
- **Everything at once:** fastest to a "complete" picture, but the links between decisions get lost.
