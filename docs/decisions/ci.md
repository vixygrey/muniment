---
status: accepted
date: 2026-12-18
area: ci
scope: estate
---

# Continuous integration

In the context of checks that ran only when someone remembered, facing update pull requests that nothing checked, we chose a CI workflow in every repository with checks, running exactly what its AGENTS.md lists, over checks run by hand, so every pull request is checked the same way, accepting that a workflow can only be tested on GitHub.

## Decision

- A repository with checks has `.github/workflows/ci.yml`, run on every pull request and every push to `main`, with read-only permissions, running exactly the commands its AGENTS.md lists.
- Its `Checks` job is required on `main`.
- Actions are pinned to full commit SHAs, with the version in a comment, and Dependabot updates them.

## Options considered

- **CI running AGENTS.md's checks (chosen):** one list, run everywhere.
- **Checks run by hand:** nothing catches what someone forgot.
- **Actions pinned to tags such as `@v7`:** easier to read, but a tag can be moved to other code.

## Consequences

- Dependabot's pull requests are checked like any other.
- A workflow's setup steps show their mistakes only in a real run on GitHub.
- A repository with no checks has no workflow.

## History

- 2026-12-13: first recorded, with Quickening's own check of its templates, which stays in Quickening (Quickening [ADR-0012](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0012-ci-workflows.md), [quickening#45](https://github.com/vixygrey/quickening/issues/45)).
