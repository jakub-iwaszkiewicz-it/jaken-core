# Human-controlled AI workflow

## Routing matrix

The following roles are a practical starting point, not benchmark claims or exclusive assignments.

| Tool | Suggested role | Evidence expected |
| --- | --- | --- |
| Claude | Architecture and code review | Constraints, proposed design, assumptions, test plan |
| ChatGPT | Drafting, implementation assistance and task execution | Deliverable, exact verification steps, limitations |
| Gemini | Research and source discovery | Source URLs, dates, primary evidence and uncertainty |
| Local tools | Compilation, scripts and reproducible checks | Commands, versions, exit codes and output |

Choose the tool that fits the task and has permitted access. Model capabilities and availability may change. Do not transfer raw private conversations, tokens or unrestricted source archives between providers.

## Handoff

1. Prepare a [task brief](../templates/task-brief.md) with objective, inputs, exclusions and acceptance criteria.
2. Select a role and a [prompt](../prompts/README.md).
3. Review the draft against primary evidence or local test results.
4. Send a minimal sanitized handoff to another reviewer only if useful.
5. Approve, revise or reject; retain a concise [decision record](../templates/decision-record.md).

## Review example

A model proposes a configuration change for an example service. The operator requests an explanation of risk and rollback, then checks the configuration with a local tool. A second AI review may identify omissions, but agreement between models does not prove correctness. The operator records the actual result or marks verification pending.

External actions require an authorized tool and confirmation; a suggested command is not evidence it was run.
