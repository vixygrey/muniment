---
status: accepted
area: process
scope: estate
---

# Approval before code

Every change in meaning to a decision record or requirement, including one added or retired, is approved in the issue before code, rather than in the pull request.
Text is cheapest to change before code depends on it, and an agent knows exactly when it may start.
The cost is a round trip in the issue before work begins.

## Decision

- The proposed text goes in the issue, in the Petition or Writ field for it ([issue-forms](issue-forms.md)) or a comment: the record's paragraph and rules, and each requirement's ID and new text.
- The maintainer approves it in a comment.
- By size, a change needs:
  - wording that changes no meaning, or a dependency or tool update: a pull request;
  - a fix or refactor keeping intended behaviour: a pull request, after an issue only if it needs discussion;
  - a change in meaning to a requirement or record: an issue, approved text and any required [cold read](cold-read.md), then the pull request.
- In an [audited](audited-profile.md) repository, a bug fix's pull request closes its Grievance ([defect-traceability](defect-traceability.md)).
- An agent starts no code before any approval it needs.
- When building shows the approved text is wrong, the change is approved in the issue again, and the pull request names any difference under its "affected" headings.

## Options considered

- **Approval in the issue, before code (chosen):** the text is settled before anything depends on it.
- **Approval in the pull request:** code gets written against unapproved text.

## Consequences

- The issue records why the text says what it says.

## History

- 2026-12-21: first recorded, from [decision-records](decision-records.md) (#16).
- 2026-12-25: what a change needs follows its size, and an audited bug fix closes its Grievance, because a wording fix or refactor gained nothing from an issue and an approval, and defect-traceability reads the Grievance (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/approval.md).
