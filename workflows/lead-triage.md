# Example automation: lead triage

Status: design specification only. No workflow engine, API integration, webhook or database is configured by this repository.

## Objective

Demonstrate a safe handoff pattern for a hypothetical support inquiry. Use fictional input and require human approval before transmitting data.

## Steps

1. Receive a synthetic inquiry with category and short description.
2. Validate required fields and reject oversized or malformed input.
3. Classify the inquiry into a bounded category or route to manual review.
4. Prepare a draft handoff without credentials or private data.
5. Ask the operator to approve, revise or reject the draft.
6. If explicitly approved in a future implementation, send to a permitted destination and record the response.
7. On failure, preserve a sanitized error record; do not retry indefinitely.

## Synthetic input

```json
{"category":"technical-support","description":"Example user cannot open a local test page."}
```

## Expected draft

Category: technical support. Suggested next action: check local service status and confirm the port. No external action authorized.

## Acceptance criteria for future implementation

Validate input, test manual-review paths, disable real delivery by default, bound retries, protect credentials, and verify the target response before reporting success. This is a design, not an executable n8n export.
