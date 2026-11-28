# Quality control

## Acceptance checklist

- [ ] The objective and exclusions match the request.
- [ ] Assertions are separated from assumptions and proposed actions.
- [ ] Important facts have appropriate primary sources or direct evidence.
- [ ] Code changes have reproducible tests or explicitly pending checks.
- [ ] Sensitive identifiers, credentials and private source material are removed.
- [ ] External actions are authorized and confirmed by the target service.
- [ ] The output and remaining limitations are documented.

## Evidence levels

| Level | Meaning |
| --- | --- |
| Proposed | Design or recommendation only |
| Inspected | Source or configuration read; no execution implied |
| Executed | A named command or action was performed |
| Verified | Result checked against explicit acceptance criteria |

A model's confident statement, a generated log, or a test file alone does not establish execution or verification. Record date, environment, command, result and limitations when available.

## Knowledge hygiene metrics

Track note count, metadata completeness, unresolved links, stale records and candidate duplicate groups. Define the scope and method before recording numbers. The demo uses illustrative entries rather than measured historical statistics.

## Publication gates

Review provenance and licensing, remove secrets, check links, validate structured metadata, review claims and confirm the remote commit. Do not infer runtime readiness from documentation checks.
