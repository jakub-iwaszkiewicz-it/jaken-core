# Knowledge architecture

The public vault demonstrates an eight-area organization inspired by earlier personal knowledge-management work. All example content was created for this repository.

| Area | Role |
| --- | --- |
| 00 Inbox | Unprocessed capture |
| 01 Learning | Learning notes |
| 02 Projects | Project records and decisions |
| 03 Knowledge | Reusable reference and maps of content |
| 04 Operations | Procedures and review |
| 05 Assets | Non-sensitive supporting resources |
| 06 Archive | Superseded or completed material |
| 99 Templates | Consistent note creation |

## Navigation

The Command Center links to an index and a project register. A map of content (MOC) links to source notes. Use vault-root paths in Obsidian wiki links to make navigation predictable.

## Metadata contract

The example notes use a simple YAML front matter subset.

```yaml
---
type: project
area: projects
status: example
reviewed: 2026-11-28
---
```

Allowed example status values: example, draft, active, archived. The reviewed field is the date of document review, not evidence of a service test. Templates use draft status and must be updated when instantiated.

## Lifecycle

Capture, classify, add metadata, link to the relevant index, review, use, and archive when superseded. Prefer one main topic per note. Keep links and evidence rather than copying entire source documents.

## Quality

Periodically inspect missing metadata, broken links, stale project status and potential duplicates. Duplicate detection is a review aid; do not delete content automatically. The public example does not reproduce historical private vault counts or claim automated audit tooling.
