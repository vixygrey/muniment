---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Defect traceability

In an audited repository, each fix names the requirements its bug breaks and adds a regression test that a requirement cites, and each release lists the bugs still open, rather than leaving defects unlinked.
Each defect can be followed from report to test, and releases show open bugs.
The cost is one more form field and one more release-notes section.

## Decision

In a repository under the [audited profile](audited-profile.md):

- Grievance, the bug-report form, has an optional "Requirements affected" field; the fix's pull request lists them under `## Requirements affected`.
- A pull request closing a `bug` issue adds a test that fails without the fix, named in the `Test:` of each requirement the bug breaks.
- A bug no requirement covers gets a new requirement citing that test, in the same pull request.
- A release's notes carry, between the opening lines and `Spec changes:`, each after one blank line, `Known issues:`, written by hand: one `#N title` line per `bug` issue open when the tag is made, or `Known issues: none.`.

## Options considered

- **Bugs linked to requirements, tests, and releases (chosen):** each defect's path is on record.
- **Bugs tracked in issues alone:** the path from report to test is reconstructed by hand.
- **A separate defect register:** a second list to keep in step with the issues.

## Consequences

- [issue-forms](issue-forms.md) and [releases](releases.md) carry these additions in audited repositories.

## History

- 2026-12-21: first recorded (#33).
