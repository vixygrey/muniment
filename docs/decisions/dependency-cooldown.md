---
status: accepted
date: 2026-12-18
area: process
scope: estate
---

# Dependency cooldown

In the context of Dependabot waiting 7 days before proposing a version, facing versions set by hand that skip that wait, we chose to refuse package versions younger than 7 days everywhere, through pnpm's own setting, over a script comparing publish dates, so a release has a week to be found broken or malicious, accepting that a fix published within the week needs a deliberate exception.

## Decision

- Every Dependabot configuration has a 7-day cooldown.
- A version set by hand is at least 7 days old.
- Node projects set `minimumReleaseAge: 10080` in `pnpm-workspace.yaml`, so pnpm refuses younger versions and writes no exception.

## Options considered

- **pnpm's minimum release age (chosen):** enforced at every install.
- **A CI script comparing publish dates:** covers any ecosystem, but is new code, and installs still take young versions.
- **pnpm's default:** a young version installs with a committed exception that turns the guard off.

## Consequences

- Dependabot's security updates skip the cooldown, so pnpm refuses such a fix until the week passes, unless the minimum is lowered for that install.
- New projects start on versions up to a week behind the newest.
- Outside pnpm, only Dependabot and review enforce the wait.

## History

- 2026-12-14: first recorded (Quickening [ADR-0019](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0019-minimum-release-age.md), [quickening#69](https://github.com/vixygrey/quickening/issues/69)).
