# Page: Dashboard

## Purpose

Monitor work and issue operational commands.

## Route

- `/dashboard`

## Required Views

- Kanban
- List, optional but recommended

## Columns

- Queued
- Running
- Needs review
- Completed
- Failed

## Actions

| Action | Meaning |
| --- | --- |
| click card | open status detail modal |
| drag card | request server command, then wait for status confirmation |
| retry | enqueue retry command |
| cancel | enqueue cancel command |

## Must Preserve

- Dragging should not be treated as final state until server confirms.
- Failed jobs must remain visible.

