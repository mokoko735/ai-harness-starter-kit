---
name: checkpoint-handoff
description: Use before ending work, switching chats, handing off to another agent, or resuming a long-running project.
---

# Checkpoint Handoff

## Purpose

Let the next chat, next agent, or future human continue without reading a long conversation.

## Files To Update

- `artifacts/checkpoints/current-checkpoint.md`
- `artifacts/handoff.md`
- optionally `artifacts/improvement-log.md`

## Procedure

1. Summarize completed work.
2. Separate unfinished work.
3. List the next 3-5 recommended tasks.
4. Record run commands, ports, env vars, and known working URLs.
5. Record failures, caveats, unresolved questions, and user preferences.
6. Link to detailed docs instead of repeating them.

## Current Checkpoint Template

```md
# Current Checkpoint

## Current State

## Completed

## Remaining

## Next Recommended Work

## Commands And Environment

## Cautions
```

## Handoff Template

```md
# Handoff

## Project

## Current State

## Important Decisions

## Next Work

## Cautions
```

## Quality Bar

- readable in 1-2 minutes
- usable as the first prompt in a new chat
- links to detailed docs instead of duplicating them

