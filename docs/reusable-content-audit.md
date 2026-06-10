# Reusable Content Audit

Date: 2026-06-10

## Extracted From

Source project:

```text
D:\program_develop\youtube-knowledge-system
```

The source project contains both domain-specific YouTube caption work and reusable AI-native project operations. This audit separates the two.

## Reusable As-Is

These can be reused across YouTube, stock analysis, research automation, document processing, and other AI-assisted software projects.

| Source | Reusable value |
| --- | --- |
| `.Codex/skills/coding-project-orchestrator` | routes work through planning, review, verification, checkpoint |
| `.Codex/skills/code-review-gate` | prevents unreviewed completion and test deletion |
| `.Codex/skills/docs-sync-check` | keeps implementation and documents aligned |
| `.Codex/skills/checkpoint-handoff` | makes long work resumable across chats |
| `artifacts/planning/10-ai-native-project-pattern.md` | frontend/backend/harness/control-plane boundary |
| `artifacts/planning/09-code-organization.md` | lightweight domain-oriented code organization |
| `artifacts/planning/07-repository-operations.md` | monorepo, Docker, GitHub, worker direction |
| `frontend-design/10-frontend-living-spec-and-visual-baseline.md` | visual baseline and browser test discipline |

## Reusable After Generalization

| Source idea | Generalized as |
| --- | --- |
| YouTube work queue | generic `WorkItem` queue |
| YouTube library | completed result library |
| YouTube dashboard | job/control-plane dashboard |
| transcript source citations | source/evidence citation model |
| caption processing job | long-running worker job |
| Codex command translation | AI command provider execution |

## Domain-Specific, Do Not Put In Core Kit

These belong in a project-specific harness, not the reusable starter kit.

- yt-dlp metadata discovery
- caption formats such as VTT/json3/srv1/ttml
- transcript segment schema
- YouTube thumbnail/channel metadata
- video workspace UI details
- subtitle translation specifics
- processed output tied to video captions

## Design Decision

This starter kit should not include YouTube-specific implementation code. It should include:

- reusable skills
- planning templates
- frontend visual baseline structure
- review and verification templates
- AI-native architecture boundaries
- worker/scheduler/control-plane concepts

Each new domain should fill in its own:

- product brief
- domain entities
- API schema
- harness pipeline
- frontend pages
- baseline screenshots
- operational commands

