---
status: accepted
date: 2026-12-18
area: process
scope: estate
---

# Dependency cooldown

Every repository refuses a package version younger than 7 days, through Dependabot's cooldown and pnpm's own setting, rather than a script comparing publish dates. A release has a week to be found broken or malicious before it arrives. The cost is that a fix published within the week needs a deliberate exception.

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
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/dependency-cooldown.md).
