---
name: coding-project-orchestrator
description: Use when starting, resuming, reviewing, documenting, or handing off a coding project. Routes to planning docs, review gates, verification, and checkpoint workflow.
---

# Coding Project Orchestrator

## Purpose

Keep coding work from becoming ad hoc. This skill coordinates document reading, task scope, implementation method, review, verification, and handoff.

The skill is domain-neutral. Project-specific knowledge lives under `artifacts/planning/`.

## Start Procedure

1. Read `artifacts/checkpoints/current-checkpoint.md`.
2. Read `artifacts/planning/README.md`.
3. Classify the user request:
   - documentation
   - feature development
   - bug fix
   - code review
   - architecture decision
   - repository/GitHub operation
   - handoff/checkpoint
4. Read only the relevant planning documents.
5. Identify task scope, success criteria, and approval points.
6. Proceed with implementation or document work.

## AI-Native Project Boundary Check

For every meaningful feature, ask:

- What does the user see in the frontend?
- What API, DB, auth, job state, or schema does the backend own?
- What judgment, collection, generation, or external tool work belongs in the harness?
- Does a worker/scheduler need to own long-running execution?
- Does a control plane need to monitor, command, retry, or approve this work?
- What artifacts, run summaries, logs, or verification records are required?

## Planning Document Routing

| Work type | Read first |
| --- | --- |
| product direction | `artifacts/planning/01-project-brief.md` |
| architecture | `artifacts/planning/02-architecture.md` |
| data/API | `artifacts/planning/03-data-and-api.md` |
| frontend | `artifacts/planning/04-frontend-living-spec.md` and `artifacts/frontend-spec/` |
| harness/worker | `artifacts/planning/05-harness-worker-and-queue.md` |
| repository/GitHub/CI | `artifacts/planning/06-repository-operations.md` |
| code organization | `artifacts/planning/07-code-organization.md` |
| control plane | `artifacts/planning/08-control-plane.md` |

## Change Checklist

Before editing, identify whether the task changes:

- frontend UI
- backend API contract
- database schema
- harness input/output contract
- worker scheduling behavior
- control-plane commands/status
- tests
- docs

## Completion Procedure

1. Summarize changed files and behavior.
2. Run or apply `code-review-gate`.
3. Check test additions, modifications, and deletions.
4. Run tests/lint/build or the closest meaningful verification.
5. Record verification under `artifacts/verification/` when useful.
6. Run or apply `docs-sync-check`.
7. Update `artifacts/checkpoints/current-checkpoint.md` when project state changes.
8. If handing off, update `artifacts/handoff.md`.

## Stop Conditions

Stop and ask the user when:

- goal is unclear
- broad architecture change is needed
- deleting existing docs/code/tests is required
- verification fails and the next step is ambiguous
- docs and implementation conflict
- push, PR, merge, deploy, or destructive Git action is requested

