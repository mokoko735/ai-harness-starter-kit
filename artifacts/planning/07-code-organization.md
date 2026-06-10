# 07. Code Organization

## Goal

Use a lightweight domain-oriented structure. Avoid heavy DDD unless the project truly needs it.

## Why

- keeps route files thin
- limits AI edit blast radius
- makes tests smaller
- separates API, DB, harness, and UI concerns
- prepares for worker/control-plane growth

## Backend Shape

```text
apps/api/src/
  api/
    routes/
    schemas/
  core/
    config.py
    database.py
    logging.py
  domain/
    models.py
    enums.py
    rules.py
  repositories/
  services/
  workers/
  main.py
```

## Backend Rules

| Folder | Owns | Avoids |
| --- | --- | --- |
| api/routes | HTTP wiring | business workflow |
| api/schemas | request/response types | persistence logic |
| core | settings, DB, logging | domain decisions |
| domain | core models/rules | HTTP request handling |
| repositories | DB access | AI/tool calls |
| services | use cases | raw SQL sprawl |
| workers | queue/dispatch | domain parsing/generation |

## Frontend Shape

```text
apps/web/src/
  app/
  features/
  shared/
  domain/
```

## Harness Shape

```text
packages/harness/src/
  collection/
  processing/
  quality/
  providers/
  runner/
  contracts/
```

## Testing Shape

```text
apps/api/tests/
packages/harness/tests/
apps/web/tests/
```

## AI Editing Rule

Before adding abstraction, ask whether the current file mixes responsibilities. Split by responsibility before inventing a framework.

