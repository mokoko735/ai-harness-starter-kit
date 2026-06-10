# AI Harness Starter Kit

Reusable project harness for AI-assisted software development.

This kit is extracted from the YouTube Knowledge System project, but it is intentionally domain-neutral. Use it when starting a new project that combines:

- frontend product surfaces
- backend API and persistence
- harness/worker execution
- AI or external tool calls
- control-plane style monitoring
- durable planning, review, verification, and handoff documents

## What This Kit Solves

AI coding often becomes hard to trust when decisions live only in chat. This kit gives both humans and AI agents a repeatable operating structure:

- where to read project intent
- where to record architecture decisions
- how to separate frontend, backend, harness, and control-plane responsibilities
- how to preserve frontend design with visual baselines
- how to review changes before claiming completion
- how to keep tests instead of deleting them casually
- how to hand work off to a new chat or another agent

## Recommended Project Shape

Copy this kit into a project root, then fill in the templates under `artifacts/`.

```text
project-root/
  AGENTS.md
  .Codex/
    skills/
      coding-project-orchestrator/
      code-review-gate/
      docs-sync-check/
      checkpoint-handoff/

  artifacts/
    planning/
    frontend-spec/
    checkpoints/
    reviews/
    verification/
    handoff.md
    improvement-log.md
```

For implementation code, this kit recommends an AI-native monorepo:

```text
project-root/
  apps/
    web/
    api/
  packages/
    harness/
    shared-contracts/
  infra/
  scripts/
```

Start smaller if needed. The important part is the responsibility boundary, not the exact folder name.

## How To Use

1. Copy the full kit into a new project root.
2. Fill in `artifacts/planning/01-project-brief.md`.
3. Update the architecture, API, frontend, harness, and operations templates.
4. Keep `AGENTS.md` in the project root.
5. Ask Codex or another coding agent to start with `coding-project-orchestrator`.
6. After each feature, run the review, verification, docs sync, and checkpoint flow.

## What Is Reusable

Reusable across projects:

- `.Codex/skills/*`
- `AGENTS.md`
- `artifacts/planning` templates
- `artifacts/frontend-spec` templates
- review and verification templates
- checkpoint/handoff format

Project-specific and should be rewritten:

- product goals
- domain schema
- API contracts
- harness pipeline internals
- frontend page names and screenshots
- deployment environments

## GitHub Strategy

This folder is designed to live as its own Git repository. After review:

```powershell
cd D:\program_develop\ai-harness-starter-kit
git init
git add .
git commit -m "Initial reusable AI harness starter kit"
```

Create a private GitHub repository first, then add it as `origin` and push.

