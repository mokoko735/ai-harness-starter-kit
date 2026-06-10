# 03. Data And API

## Core Data Concept

Use `WorkItem` as the cross-surface unit of work.

Suggested fields:

| Field | Purpose |
| --- | --- |
| id | stable identifier |
| title | user-facing title |
| input_type | url, file, ticker, topic, command, etc. |
| input_payload | original input |
| work_type | kind of processing |
| status | queued/running/needs_review/completed/failed/archived |
| assigned_agent | harness/agent responsible |
| current_job_id | active execution job |
| result_ref | pointer to completed result |
| created_at | creation time |
| updated_at | last update |
| completed_at | completion time |

## Job And Step Model

Use jobs for execution attempts.

```text
WorkItem
  -> Job
    -> JobStep[]
```

Suggested job states:

```text
queued
running
retry_waiting
needs_review
succeeded
failed
cancelled
```

## API Table

| Method | Path | Purpose | Input | Output |
| --- | --- | --- | --- | --- |
| POST | `/api/work-items` | create queued work | work input | work item |
| GET | `/api/work-items` | list work items | filters | list |
| GET | `/api/work-items/{id}` | get work item | id | item |
| POST | `/api/work-items/{id}/commands` | start/retry/cancel/archive | command | command result |
| GET | `/api/work-items/{id}/result` | get completed result | id | result |
| GET | `/api/jobs/{id}` | get job state | id | job |
| GET | `/api/dashboard` | get control-plane view | filters | grouped work |

## Contract Rules

- API responses should be stable and typed.
- Frontend should not infer hidden DB states.
- Failed states must include meaningful error code and message.
- Completed results must link back to input/source artifacts.
- IDs used for UI citations should be human-friendly when displayed.

## Open Questions

- 

