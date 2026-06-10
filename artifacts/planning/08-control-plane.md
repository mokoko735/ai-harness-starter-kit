# 08. Control Plane

## Purpose

The control plane is the surface for monitoring and commanding work.

It may be part of the current app at first and later become a separate project.

## Required Concepts

- WorkItem
- Job
- JobStep
- JobCommand
- Artifact
- Agent/Worker identity
- Error and retry state

## Dashboard Views

Start with:

```text
Queued
Running
Needs review
Completed
Failed
```

Support list and kanban views when useful.

## Command Flow

```text
User action
  -> API stores command
  -> scheduler reads command
  -> worker starts/stops/retries work
  -> status updates in DB
  -> frontend receives polling/SSE update
  -> UI confirms final state
```

## Commands

Examples:

- start
- retry
- cancel
- pause
- resume
- mark_needs_review
- archive

## Observability

Each job should eventually expose:

- input
- current step
- progress
- worker
- logs
- artifacts
- error code/message
- retry count
- token/usage summary if available

## MVP Boundary

It is acceptable for early MVP control-plane screens to show status only. But the API and DB should not prevent later command-driven orchestration.

