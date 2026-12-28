---
status: accepted
area: process
scope: estate
---

# Dependency updates

Every repository's Dependabot groups each ecosystem's minor and patch version updates into one pull request a week, rather than opening one pull request per update. Each merge leaves every other open pull request behind `main`, needing a rebase, so fewer pull requests mean fewer rebases. The cost is that one broken update holds back the rest of its group.

## Decision

- `.github/dependabot.yml` gives every `package-ecosystem` entry a weekly schedule.
- Every entry except `rust-toolchain` has one group, `minor-and-patch`, with `update-types: [minor, patch]` and no `dependency-type`, so it covers every dependency Dependabot updates.
- Major updates, `rust-toolchain` updates, and security updates each arrive in their own pull request.
- Minor, patch, and major are as Dependabot classifies them.

## Options considered

- **Grouped minor and patch updates (chosen):** a few pull requests a week.
- **One pull request per update:** each merge sends the rest back for a rebase.
- **One group for every update, majors included:** one breaking change holds back every routine update.

## Consequences

- A new Rust release changes the lints, so it gets its own review.
- A broken update in a group is fixed in that pull request, or held back with `ignore` until a fixed version arrives.

## History

- 2026-12-28: first recorded (#65).
