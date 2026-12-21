---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Approval before code

A decision record's new text, and every requirement added, retired, or changed in meaning, is approved in the issue before code, rather than first seen in the pull request.
Text is cheapest to change before code depends on it, and an agent knows exactly when it may start.
The cost is a round trip in the issue before work begins.

## Decision

- The proposed text goes in the issue, in the Petition or Writ field for it ([issue-forms](issue-forms.md)) or in a comment: the record's paragraph and rules, and each requirement's ID and new text.
- The maintainer approves it with a comment saying so.
- Wording fixes that change no meaning skip approval and go straight to a pull request.
- An agent starts no code on the issue before approval.
- When building shows the approved text is wrong, the change is proposed and approved in the issue again; the pull request names any difference under its "affected" headings.

## Options considered

- **Approval in the issue, before code (chosen):** the text is settled before anything depends on it.
- **Approval in the pull request:** text and code are reviewed together, but after code is written against unapproved text.

## Consequences

- A change with no record or requirement text needs no approval step.
- The issue holds the history of why the text says what it says.

## History

- 2026-12-21: first recorded, from [decision-records](decision-records.md) (#16).
