# Decision records

Each file records the current decision on one topic, in the format [decision-records.md](decision-records.md) sets out.
Records with `scope: estate` bind every repository on the estate; other repositories link to them and keep no copy.
To add one, copy [_template.md](_template.md) to `<topic>.md` and add a row below.
This index is kept by hand until Hedgewitch generates it ([vixygrey/hedgewitch#58](https://github.com/vixygrey/hedgewitch/issues/58)).

| Topic | Decision | Scope | Status |
| :--- | :--- | :--- | :--- |
| [brand-guide](brand-guide.md) | The estate's master brand guide and theme rules live in Muniment, and rooms link to them | estate | Accepted |
| [ci](ci.md) | Every repository with checks runs exactly its AGENTS.md checks in CI, with Actions pinned to commit SHAs | estate | Accepted |
| [decision-records](decision-records.md) | Decisions are recorded in one rewritable file per topic, above a threshold | estate | Accepted |
| [dependency-cooldown](dependency-cooldown.md) | Package versions younger than 7 days are refused, by Dependabot and by pnpm | estate | Accepted |
| [gh-commands](gh-commands.md) | A short, named list of gh commands runs without asking; every other one needs approval | estate | Accepted |
| [issue-forms](issue-forms.md) | Every repository files issues as a Grievance, Petition, or Writ, and shares one pull request template | estate | Accepted |
| [landing](landing.md) | Pull requests land as GitHub merge commits, with no bypass of the rules on main | estate | Accepted |
| [line-endings](line-endings.md) | Every text file is stored with LF, through .gitattributes | estate | Accepted |
| [linting-and-formatting](linting-and-formatting.md) | Node projects lint with type-aware ESLint and format with Prettier; Markdown is linted with rumdl | estate | Accepted |
| [requirement-areas](requirement-areas.md) | Requirements live in optional files per area, each anchored to tests or not | estate | Accepted |
| [secret-scanning](secret-scanning.md) | gitleaks scans every commit and every push, through pre-commit hooks | estate | Accepted |
| [toolchains](toolchains.md) | Toolchains and packages are pinned exactly, and Dependabot keeps every pin current | estate | Accepted |
| [version-control](version-control.md) | git is the only version control tool | estate | Accepted |

## Former numbers

Records first written in Quickening as numbered ADRs, and the topic each now lives in.
Each link is the record's last text in Quickening.

| Former record | Topic |
| :--- | :--- |
| Quickening [ADR-0001](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0001-record-decisions.md) | [decision-records](decision-records.md) |
| Quickening [ADR-0003](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0003-theme-rules-in-master-guide.md) | [brand-guide](brand-guide.md) |
| Quickening [ADR-0004](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0004-issue-and-pull-request-templates.md) | [issue-forms](issue-forms.md) |
| Quickening [ADR-0006](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0006-rust-toolchain-pin.md) | [toolchains](toolchains.md), for pinning and Dependabot; Quickening keeps how new Rust projects pick their release |
| Quickening [ADR-0008](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0008-jj-by-default.md) | [version-control](version-control.md) |
| Quickening [ADR-0008](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0008-jj-by-default.md) | [gh-commands](gh-commands.md) |
| Quickening [ADR-0009](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0009-lf-line-endings.md) | [line-endings](line-endings.md) |
| Quickening [ADR-0010](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0010-typescript-toolchain.md) | [toolchains](toolchains.md), for the Node toolchain; Quickening keeps how its Node kinds are created |
| Quickening [ADR-0012](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0012-ci-workflows.md) | [ci](ci.md), for each repository's CI; Quickening keeps the check of its own templates |
| Quickening [ADR-0013](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0013-secret-scanning.md) | [secret-scanning](secret-scanning.md) |
| Quickening [ADR-0014](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0014-linting-and-formatting.md) | [linting-and-formatting](linting-and-formatting.md) |
| Quickening [ADR-0015](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0015-markdown-lint.md) | [linting-and-formatting](linting-and-formatting.md), for the shared Markdown configuration; Quickening keeps the CI part |
| Quickening [ADR-0017](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0017-gh-commands-without-asking.md) | [gh-commands](gh-commands.md) |
| Quickening [ADR-0018](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0018-push-scan-always-runs.md) | [secret-scanning](secret-scanning.md) |
| Quickening [ADR-0019](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0019-minimum-release-age.md) | [dependency-cooldown](dependency-cooldown.md) |
| Quickening [ADR-0020](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0020-land-workflow.md) | [landing](landing.md) |
| Quickening [ADR-0021](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0021-git-alone.md) | [version-control](version-control.md) |
| Quickening [ADR-0022](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0022-merge-commits.md) | [landing](landing.md) |
