# 05. Harness, Worker, And Queue

## Purpose

Long-running AI/tool work should not live inside a single blocking API request once the workflow becomes stable.

## Recommended Flow

```text
Frontend
  -> API creates WorkItem and Job
  -> DB stores status=queued
  -> Worker claims queued job
  -> Harness executes collection/analysis/generation
  -> Worker stores steps, artifacts, result, errors
  -> Frontend polls or receives SSE updates
```

## Worker Scheduler Responsibilities

- claim queued jobs
- mark running
- limit concurrency
- run steps
- store progress
- retry failed steps when safe
- recover stale running jobs
- respect cancel/pause commands

## Executor Responsibilities

- call external tools
- call AI command providers such as `codex exec`
- validate structured outputs
- write artifacts
- return summary and errors

## MVP Queue

PostgreSQL can be enough at first:

```text
jobs table
  status
  locked_by
  locked_until
  retry_count
  priority
```

Move to Redis/Celery/RQ/Arq only when concurrency, throughput, and retry complexity justify it.

## Codex Exec Notes

`codex exec` runs a local CLI process. File access and commands run on the local/worker machine, while model reasoning uses OpenAI remotely.

Use it for:

- structured translation
- summarization
- code review
- log triage
- report generation

Prefer:

- explicit prompts
- output schemas
- JSON validation
- retry on parse/capacity failures
- low initial concurrency

