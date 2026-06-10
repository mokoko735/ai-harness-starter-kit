# Page: Library

## Purpose

Show completed results only.

## Route

- `/library`

## Data Dependencies

| Data | API | Required |
| --- | --- | --- |
| completed work results | `GET /api/work-items?status=completed` | yes |

## Actions

| Action | Result |
| --- | --- |
| click title/card | open workspace/result |

## Must Preserve

- No explicit "open" button required if card/title is clickable.
- Do not show queued/running/failed work as completed library results.

