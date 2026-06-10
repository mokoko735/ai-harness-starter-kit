# Flow: Submit Primary Work

## Goal

User creates a new work item and starts or queues processing.

## Steps

| Step | Actor | Action | Expected UI |
| --- | --- | --- | --- |
| 1 | user | enters primary input | default page |
| 2 | frontend | calls create API | loading |
| 3 | backend | stores WorkItem queued | queue/dashboard updated |
| 4 | worker | processes work | running state |
| 5 | worker | stores result | completed state |
| 6 | user | opens result | workspace |

## Failure Paths

- invalid input
- API failure
- worker failure
- AI/tool output failure
- timeout

## Verification

- WorkItem is created.
- It is not shown in library until completed.
- Failure is visible.

