---
name: docs-sync-check
description: Use after API, DB schema, pipeline, frontend flow, worker, control-plane, or repository operation changes to keep docs aligned with implementation.
---

# Docs Sync Check

## Purpose

Keep implementation and documentation from saying different things.

## Check Procedure

1. Review changed files.
2. Classify changed areas.
3. Find related planning docs.
4. Decide if docs need updates.
5. Apply small updates immediately when safe.
6. Record deferred documentation work in `artifacts/improvement-log.md` or a review note.

## Area Map

| Changed area | Check |
| --- | --- |
| product scope | `artifacts/planning/01-project-brief.md` |
| architecture | `artifacts/planning/02-architecture.md` |
| data/API | `artifacts/planning/03-data-and-api.md` |
| frontend | `artifacts/planning/04-frontend-living-spec.md`, `artifacts/frontend-spec/` |
| harness/worker | `artifacts/planning/05-harness-worker-and-queue.md` |
| repository/CI/GitHub | `artifacts/planning/06-repository-operations.md` |
| code organization | `artifacts/planning/07-code-organization.md` |
| control plane | `artifacts/planning/08-control-plane.md` |

## Decision Rules

- If docs are future plans, mark them as planned.
- If implementation differs from docs, update one of them.
- Do not write uncertain ideas as settled decisions.
- Keep human-readable planning docs short.
- Move detailed debate into separate docs when needed.

## Output Template

```md
# Docs Sync Check

## Checked Areas

-

## Needed Updates

-

## No Update Needed

-
```

