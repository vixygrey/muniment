# Decision records

Each file records the current decision on one topic, in the format [decision-records.md](decision-records.md) sets out.
Records with `scope: estate` bind every repository on the estate; other repositories link to them and keep no copy.
To add one, copy [_template.md](_template.md) to `<topic>.md`, then run `hedgewitch tend --index` to write its row in the table below, which Hedgewitch generates.

<!-- tend:topics -->

| Topic | Area | Scope | Status |
| :--- | :--- | :--- | :--- |
| [Agent neutrality](agent-neutrality.md) | process | estate | Accepted |
| [Approval before code](approval.md) | process | estate | Accepted |
| [Audited profile](audited-profile.md) | process | estate | Accepted |
| [Authorship and review](authorship-and-review.md) | process | estate | Accepted |
| [Brand guide](brand-guide.md) | brand | estate | Accepted |
| [Continuous integration](ci.md) | ci | estate | Accepted |
| [Cold read](cold-read.md) | process | estate | Accepted |
| [Data inventory](data-inventory.md) | process | estate | Accepted |
| [Decision records](decision-records.md) | process | estate | Accepted |
| [Defect traceability](defect-traceability.md) | process | estate | Accepted |
| [Dependency cooldown](dependency-cooldown.md) | process | estate | Accepted |
| [Dependency updates](dependency-updates.md) | process | estate | Accepted |
| [Design documents](design-documents.md) | process | estate | Accepted |
| [Formats and test vectors](formats-and-vectors.md) | process | estate | Accepted |
| [gh commands](gh-commands.md) | process | estate | Accepted |
| [Glossary](glossary.md) | process | estate | Accepted |
| [Issue forms and pull request template](issue-forms.md) | process | estate | Accepted |
| [Landing pull requests](landing.md) | process | estate | Accepted |
| [Licence policy](licence-policy.md) | process | estate | Accepted |
| [Line endings](line-endings.md) | process | estate | Accepted |
| [Linting and formatting](linting-and-formatting.md) | process | estate | Accepted |
| [Project documents](project-documents.md) | process | estate | Accepted |
| [Record format](record-format.md) | process | estate | Accepted |
| [Release evidence](release-evidence.md) | process | estate | Accepted |
| [Releases](releases.md) | process | estate | Accepted |
| [Requirement IDs](requirement-ids.md) | process | estate | Accepted |
| [Requirement metadata](requirement-metadata.md) | process | estate | Accepted |
| [Secret scanning](secret-scanning.md) | process | estate | Accepted |
| [Specs](specs.md) | process | estate | Accepted |
| [Status](status.md) | process | estate | Accepted |
| [Threat model](threat-model.md) | process | estate | Accepted |
| [Toolchains and pins](toolchains.md) | dependencies | estate | Accepted |
| [Version control](version-control.md) | process | estate | Accepted |

<!-- /tend:topics -->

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
