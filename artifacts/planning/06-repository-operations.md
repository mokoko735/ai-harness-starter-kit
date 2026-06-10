# 06. Repository Operations

## Repository Strategy

Default to monorepo for early AI-native products.

Reasons:

- frontend/backend/harness contracts change together
- AI and humans can inspect full context
- PRs can include contract and implementation together
- Docker images can still be split later

## Branch Strategy

- `main`: stable baseline
- `codex/*`: Codex-created branches
- `feature/*`: feature work
- `fix/*`: bug fixes
- `docs/*`: documentation-only changes

## Commit Rules

- Keep commits focused.
- Include tests or verification notes.
- Do not delete tests casually.
- Update docs when contracts change.

## GitHub Rules

Ask before:

- creating a remote repository
- pushing
- opening PR
- merging
- deleting branches

## CI/CD Direction

Path-based CI can separate:

- web build/tests
- API tests/migrations
- harness contract tests
- docs checks

## Docker Direction

Docker Compose should eventually run:

```text
db
api
worker
web
```

Keep local command-based development available for fast iteration.

