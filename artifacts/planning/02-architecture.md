# 02. Architecture

## Recommended Shape

Use an AI-native monorepo unless there is a clear reason to split repositories.

```text
project-root/
  apps/
    web/
    api/
  packages/
    harness/
    shared-contracts/
  infra/
  scripts/
  artifacts/
```

## Responsibility Boundaries

| Layer | Owns | Avoids |
| --- | --- | --- |
| Frontend | user input, status display, result review | direct AI/tool execution |
| Backend | API, DB, auth, job state, contracts | long-running harness work |
| Worker/Scheduler | claiming jobs, retries, timeouts, concurrency | UI logic |
| Harness | external tools, AI calls, parsing, generation, validation | HTTP route handling |
| Control Plane | monitoring, commands, approvals, logs | domain internals |

## Runtime Services

MVP may start with fewer services.

```text
web
api
db
worker
queue/cache, optional
```

## Docker Direction

Use Docker Compose once API, DB, worker, and web are stable enough to run together.

```text
docker compose up
  -> db
  -> api
  -> worker
  -> web
```

Docker does not remove all commands. It stores long commands, ports, and environment variables in repeatable config.

## Deployment Notes

- Monorepo does not mean one deployment unit.
- Build web, api, and worker separately when needed.
- Keep DB migrations explicit.
- Keep worker concurrency configurable.

## Architecture Decisions

| Date | Decision | Reason |
| --- | --- | --- |
| | | |

