---
status: accepted
area: process
scope: estate
---

# Secret scanning

Every repository scans for secrets with gitleaks through pre-commit, before each commit and each push, rather than relying on GitHub's push protection alone. A secret is refused before it leaves the machine. The cost is that a clone without its hooks installed scans nothing.

## Decision

- `.pre-commit-config.yaml` runs gitleaks' own hook, pinned by full commit SHA with a `# frozen:` comment, twice: unchanged at `pre-commit`, scanning staged changes, and at `pre-push`, its `entry` scanning `$PRE_COMMIT_FROM_REF..$PRE_COMMIT_TO_REF`.
- The push hook sets `always_run: true` and `pass_filenames: false`, so a secret added and removed within one push is still found; any hook that checks commits rather than files does the same.
- Each clone installs both hooks once: `pre-commit install --hook-type pre-commit --hook-type pre-push`.
- Dependabot updates the hook weekly, with the 7-day cooldown.

## Options considered

- **gitleaks through pre-commit (chosen):** catches secrets on the machine.
- **GitHub's push protection alone:** fewer rules, acts after the secret is in history, and paid for private repositories.
- **gitleaks' published hook alone:** scans nothing at push time.

## Consequences

- `--no-verify`, or a clone without the hooks, skips the scan.
- pre-commit builds gitleaks from source on first use, which needs the network.
- Every push runs a gitleaks scan of its outgoing commits.
- Only gitleaks' default rules apply; a repository with private terms adds its own.

## History

- 2026-12-14: first recorded, from Quickening's [ADR-0013](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0013-secret-scanning.md), with scans at commit with git and at push through `jj push` ([quickening#56](https://github.com/vixygrey/quickening/issues/56)).
- 2026-12-14: the push scan always runs (Quickening [ADR-0018](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0018-push-scan-always-runs.md), [quickening#67](https://github.com/vixygrey/quickening/issues/67)).
- 2026-12-16: the push scan runs through git's installed hook (Quickening [ADR-0021](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0021-git-alone.md), [quickening#80](https://github.com/vixygrey/quickening/issues/80)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/secret-scanning.md).
