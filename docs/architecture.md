# Architecture

![Human-controlled workflow](../assets/architecture.svg)

CORE is a set of portable documents and templates, not a deployed software stack. The human operator is the control boundary and remains responsible for task selection, review and approval.

| Layer | Responsibility | Artifact |
| --- | --- | --- |
| Intake | Define task, constraints and sensitivity | [Task brief](../templates/task-brief.md) |
| Routing | Select a suitable model or local tool | [AI workflow](ai-workflow.md) |
| Execution | Draft, research or analyze with permitted context | [Prompt library](../prompts/README.md) |
| Verification | Check outputs against evidence and constraints | [Quality control](quality-control.md) |
| Knowledge | Retain approved, sanitized information | [Demo vault](../demo-vault/Start.md) |
| Optional action | Execute an authorized operation with bounded permissions | [Workflow design](../workflows/lead-triage.md) |

## Boundaries

Model outputs are untrusted until reviewed. Private sources stay outside the public repository. A proposed action is not a completed action; external writes require explicit approval and successful confirmation. No component in CORE invokes a model API or external service.

## Interfaces

The handoff is plain text using a consistent task brief and evidence record, not an implemented API. This makes the design tool-independent and keeps the operator in control.
