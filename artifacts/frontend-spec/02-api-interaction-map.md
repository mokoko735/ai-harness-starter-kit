# API Interaction Map

## Purpose

Record which pages call which APIs and what states they must handle.

## Table

| Page/Flow | API | Trigger | Success UI | Failure UI |
| --- | --- | --- | --- | --- |
| Home submit | `POST /api/work-items` | user submits input | queued item | error message |
| Queue load | `GET /api/work-items?status=queued` | page load | list | empty/error |
| Dashboard load | `GET /api/dashboard` | page load/poll | grouped cards | error |
| Library load | `GET /api/work-items?status=completed` | page load | result list | empty/error |
| Workspace load | `GET /api/work-items/{id}/result` | route open | result detail | error |

## State Requirements

Each API-driven page should define:

- loading
- empty
- success
- error
- retry if relevant

