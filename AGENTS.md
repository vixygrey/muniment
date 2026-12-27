# AGENTS.md

Guidance for AI coding agents working in this repository.
People should start with the [README](README.md), [CONTRIBUTING.md](CONTRIBUTING.md), and the decision records in [docs/decisions/](docs/decisions/); this file is the short version for agents.

## What this project is

Muniment keeps the rules every repository on the estate shares: the estate-wide decision records, and the theme rules and master brand guide.
Records with `scope: estate` bind every repository on the estate: a change to one changes the estate's rules, and Quickening's templates and each existing repository follow through their own issues.

**Current status: in use.** The details are in the [README](README.md).

## Read before you change anything

| If you are changing... | Read first |
| :--- | :--- |
| Anything | The index in [docs/decisions/](docs/decisions/) |
| A design choice | The relevant record in [docs/decisions/](docs/decisions/) |
| Code under a spec's `paths`, once there are any | The spec in `docs/specs/` |
| How decisions or requirements are recorded | [decision-records.md](docs/decisions/decision-records.md) and [specs.md](docs/decisions/specs.md) |
| Any user-facing text, command output, or wording a model reads | The [Theme rules](#theme-rules) below and [.assets/BRAND.md](.assets/BRAND.md) |
| Commits, branches, or pull requests | [CONTRIBUTING.md](CONTRIBUTING.md#version-control) |

Add a row whenever a decision record governs a specific area of the code.

## Document hierarchy

Documents are layered, and a derived document never contradicts its source.

1. `docs/decisions/<topic>.md`: the decisions, recorded only above the threshold in [decision-records.md](docs/decisions/decision-records.md), and rewritten in place with a dated History line once the issue approves the new text.
2. `docs/specs/<spec>.md`, once part of the repository needs written requirements: each requirement with the test or check that shows it, in the [specs.md](docs/decisions/specs.md) format.
3. Everything else.

Change the source first, and every derived document in the same change.
Write as [CONTRIBUTING.md](CONTRIBUTING.md#writing-style) says, with one sentence per line.

## What a change needs

| Change | What it needs |
| :--- | :--- |
| Wording that changes no meaning, or a dependency or tool update | A pull request |
| A fix or refactor that keeps the intended behavior | A pull request, after an issue only if it needs discussion |
| A new or changed requirement or decision record | An issue, its text approved there, then the pull request |

This is the [approval.md](docs/decisions/approval.md) record.
File an issue with the form that fits: Grievance (bug report), Petition (feature request), or Writ (planned work), and put proposed record or requirement text in its "Proposed decision and requirement changes" field.
Start no code before an approval the change needs.

## Theme rules

Muniment is a room in the estate, the shared theme across [vixygrey](https://github.com/vixygrey)'s repositories; each repository is a room in it.
Where the theme may and may not appear is set once for every room, in the [Theme rules](.assets/BRAND.md#theme-rules) of the estate's master guide, which Muniment keeps ([brand-guide.md](docs/decisions/brand-guide.md)).
A change to them changes them for every room.
If Muniment adopts stricter rules of its own, record them in a decision record and list them here.

## Do it right the first time

The correct solution is the only acceptable one, however much work it takes.

- Fix the root cause. No hacks, workarounds, or `TODO` that papers over a known problem; out-of-scope work gets its own issue.
- Never silence a signal: no skipped or weakened tests, lints, CI checks, or compiler warnings. A suppressed lint says why the lint is wrong in that place.
- Never swallow an error.
- Code never detects or bends around a test.
- If the right fix conflicts with a decision record, stop, propose the record's new text in the issue, and wait for approval.
- If the right fix is bigger than the task, say so and get agreement, rather than ship a smaller workaround.

## Version control

[CONTRIBUTING.md](CONTRIBUTING.md#version-control) has the full rules. The ones agents break most:

- Branch from the latest `origin/main` as `<type>/<issue-number>-<short-slug>`, and rebase on it; never merge `main` into a branch, or use GitHub's **Update branch** button.
- Sign every commit, and never skip the hooks with `--no-verify`.
- One logical change per commit, each one building and passing on its own, as a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) with a `Refs: #N` footer when there is an issue.
- Never commit secrets, credentials, or build output.
- A pull request's body follows the template, with "None." under a heading rather than deleting it. The maintainer merges.

## GitHub CLI

These `gh` commands run without asking first:

- every `gh issue` command except `gh issue delete` and `gh issue transfer`;
- `gh pr create`, `gh pr checkout`, `gh pr status`, `gh pr checks`, `gh pr view`, and `gh pr list`;
- `gh run list`, `gh run watch`, and `gh run view`.

Every other `gh` command needs the user's approval, each time, before it runs: for example `gh pr merge`, `gh pr edit`, `gh pr comment`, `gh issue delete`, `gh repo`, `gh release`, and `gh api`.
Say what the command will do and wait for a yes; approval for one command never covers the next.

## Checks

```sh
hedgewitch tend       # decision records and specs, with the Hedgewitch release CI pins
```

Run it before every pull request; the CI workflow in `.github/workflows/ci.yml` runs it on every pull request and every push to `main`.
Install the release that workflow names from Hedgewitch's [Releases](https://github.com/vixygrey/hedgewitch/releases) page, checked against its `SHA256SUMS`.

## When you're unsure

- If a request conflicts with an accepted decision, stop and say so instead of quietly diverging.
- If a feature might fall outside the project's scope, ask before building it.
- Prefer a smaller, complete change over a larger, partial one, but never a smaller incorrect one.
