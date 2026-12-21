---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Cold read

New or changed estate records, and requirements, threat models, and decision records in [audited](audited-profile.md) repositories, are read cold by an agent that, given only the text and its format references, lists its assumptions, rather than every draft or the author alone.
Ambiguity surfaces where a guess costs most.
The cost is an agent run per such draft, outside CI.

## Decision

- `skills/cold-read/SKILL.md` in Muniment is the one shared prompt, a Claude Code skill or plain prompt; repositories keep no copy.
- The reader is given no repository or code, and told to use no tools.
- Before [approval](approval.md), the author runs it on the issue's draft and posts the result there: required for the texts above, and elsewhere on the maintainer's request.
- A draft changed afterwards, other than to fix what it listed, is read again.
- Each assumption is fixed in the text or answered in the issue as deliberate, with a reason.
- The pull request's `## Requirements affected` section links each cold read that ran.
- `tend` does not run it: it needs a model, and its results vary.

## Options considered

- **Required where text binds the estate or faces audit (chosen):** the reads go where a guess costs most.
- **On every draft:** little to find in low-stakes repositories.
- **The author's review alone:** the author reads in what they meant.

## Consequences

- Where a cold read runs, approval comes after it is posted and each assumption fixed or answered.
- Every cold read uses the prompt as it is on Muniment's `main`.

## History

- 2026-12-21: first recorded (#24).
- 2026-12-21: required only for estate records and audited repositories, and on request elsewhere (#45); [the old text](https://github.com/vixygrey/muniment/blob/6893b5ebfa3c03ceda52cc95c7382f4496e4eaf7/docs/decisions/cold-read.md).
