---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Release evidence

An audited repository attaches each release's evidence to the release itself, its test report, tend output, traceability matrix, SBOM, and build provenance attestation, rather than leaving it in CI logs that expire.
Evidence for any release stays available as long as the release does.
The cost is a longer release workflow.

## Decision

- In a repository under the [audited profile](audited-profile.md), the release workflow publishes a release only when the tests and `tend` pass, with these assets already uploaded: JUnit XML reports for every test it runs, `tend`'s output, the `tend --matrix` matrix, and a CycloneDX SBOM per published package, from the language's CycloneDX tool.
- Build provenance and SBOM attestations, for every file the release publishes, stay in GitHub's attestation store, as in [Hedgewitch's release workflow](https://github.com/vixygrey/hedgewitch/blob/4ccd86f3e3b67b4cc89ddb1e031ad5ca38d2ce81/.github/workflows/release.yml).
- `SHA256SUMS` covers every uploaded asset, and the tag is signed.
- Releases and their assets are never deleted or replaced.
- A repository that deploys without tagging releases records each deployment as a prerelease of the deployed commit, under the same rules.

## Options considered

- **Evidence attached to the release (chosen):** it lasts as long as the release.
- **CI logs and artifacts:** GitHub deletes them after 90 days by default.
- **Evidence kept by hand:** missed under deadline.

## Consequences

- `walk` reports an audited release missing an asset or attestation (vixygrey/hedgewitch#100).

## History

- 2026-12-21: first recorded (#29).
