# Page: Home

## Purpose

Start a new work item.

## Route

- `/`

## Data Dependencies

| Data | API | Required |
| --- | --- | --- |
| none initially | none | no |

## Layout Contract

- Sidebar/topbar remain consistent with the app frame.
- Main area focuses on one primary input.
- Do not add unrelated previews unless explicitly requested.

## Actions

| Action | UI | API | Success | Failure |
| --- | --- | --- | --- | --- |
| create work | primary input submit | `POST /api/work-items` | queue item created | error state |

## States

- default
- loading
- error

## Must Preserve

- Single clear primary action.
- No fake completed result shown after submit.

