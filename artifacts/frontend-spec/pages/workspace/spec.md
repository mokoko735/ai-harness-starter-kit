# Page: Workspace

## Purpose

Inspect one completed or processing work item in detail.

## Route

- `/workspace/:id`

## Data Dependencies

| Data | API | Required |
| --- | --- | --- |
| work item | `GET /api/work-items/{id}` | yes |
| result | `GET /api/work-items/{id}/result` | when completed |

## Layout Contract

Adapt to the domain, but keep a clear split between:

- target/source information
- generated result
- evidence/source references
- processing status

## Must Preserve

- Result claims should link to evidence when possible.
- Evidence citations should be human-readable.
- Failed/processing states should not look like completed results.

