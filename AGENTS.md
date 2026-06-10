# Project Harness Guide

This project uses a lightweight AI harness. The harness does not replace Superpowers or any coding methodology plugin. It gives the agent durable project memory, document routing, review gates, verification records, and handoff structure.

## Core Rule

Before implementation, read only the planning documents that match the task. Do not load every long document by default.

Default start:

1. Read `artifacts/checkpoints/current-checkpoint.md`.
2. Read `artifacts/planning/README.md`.
3. Select the relevant planning document.
4. Use the appropriate skill from `.Codex/skills`.
5. Implement, review, verify, document, and checkpoint.

## AI-Native Responsibility Boundaries

Use these boundaries when deciding where code belongs.

| Layer | Owns | Avoids |
| --- | --- | --- |
| Frontend | user input, state display, result inspection | direct AI execution, DB inference |
| Backend | API, persistence, auth, job state, contracts | long-running judgment/execution logic |
| Harness | collection, reasoning, generation, external tool calls, validation | UI rendering, route handling |
| Worker/Scheduler | job claiming, retries, concurrency, timeout recovery | product UI decisions |
| Control Plane | commands, approvals, monitoring, logs, retries | domain execution internals |

Backend may run harness inline during early MVP work, but long-running AI/tool execution should move to worker/scheduler when the workflow stabilizes.

## Natural Language Routing

When the user says one of these, prefer `coding-project-orchestrator`:

- "start the next task"
- "continue"
- "what remains?"
- "review the code"
- "prepare handoff"
- "make this reusable"
- "sync docs with implementation"

## Human Approval Required

Ask before:

- deleting documents, tests, or user changes
- changing repository structure broadly
- creating or deleting Git branches
- pushing, creating PRs, merging, or deploying
- changing credentials or production settings
- running destructive commands

## Documentation Rules

- Important decisions go into `artifacts/planning/` or `artifacts/improvement-log.md`.
- Current state goes into `artifacts/checkpoints/current-checkpoint.md`.
- New-chat handoff goes into `artifacts/handoff.md`.
- Review findings go into `artifacts/reviews/`.
- Test and verification evidence goes into `artifacts/verification/`.
- Frontend visual baselines go into `artifacts/frontend-spec/`.

## Completion Rule

Do not claim completion until:

- tests or appropriate verification were run
- code review gate was considered
- docs sync was considered
- checkpoint or handoff was updated when the work meaningfully changes project state

