# ADR-0002: PR-based workflow

- **Status:** accepted
- **Date:** 2026-12-02

## Context

Even as a solo project, the workflow is itself a cross-cutting concern worth practicing. Changes span several repositories (a library change plus its adoption in a service), so traceability across repos matters.

## Decision

- **`main` is protected** in every repo: changes land through a pull request with passing status checks. Required approvals are set to 0 while the project has a single contributor. A review pass (human or AI) before merging stands in for a second pair of eyes.
- **Squash-merge** to keep history readable.
- **Conventional commit** prefixes: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- **Plan lives in issues:** in this repo, each roadmap milestone (M1, M2, ...) is a GitHub milestone and each step an issue. Satellite repo PRs link back with `Part of tiagorocha94/platform-lab#N`.
- **PR template** includes a *Related PRs* section. Cross-repo changes list every PR and the merge order.
- **Cross-repo change flow:**
  1. Open and merge the library PR.
  2. Tag the module (for example `health/v0.2.0`).
  3. Open the consumer PR bumping the version.
  Locally, `go.work` is used to iterate before tagging.
- **CI guards (added with the first Go code):** `gofmt`, `go vet`, `go test -race`, `govulncheck`, plus a check that rejects `replace` directives in `go.mod`.

## Consequences

- Every change is reviewable and linked to its plan item.
- Slightly more ceremony per change. The day-one rule set is deliberately minimal, and more rules are added when friction shows up, each recorded in an ADR.

## Alternatives considered

- **Direct pushes to `main`:** faster, but skips the practice and loses traceability.
- **Mandatory approvals:** blocks a single-contributor repo. Revisit if collaborators join.
