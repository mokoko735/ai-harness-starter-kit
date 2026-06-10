# Page: Queue

## Purpose

Show work saved for later or ready to process.

## Route

- `/queue`

## Data Dependencies

| Data | API | Required |
| --- | --- | --- |
| queued work items | `GET /api/work-items` | yes |

## Actions

| Action | API | Result |
| --- | --- | --- |
| start | `POST /api/work-items/{id}/commands` | status changes to running/queued-for-worker |
| remove/archive | `POST /api/work-items/{id}/commands` | item removed from queue |

## Must Preserve

- Starting work should not falsely mark it completed.
- Work can remain on the page while processing starts.

