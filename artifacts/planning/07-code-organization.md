# 07. 코드 구조

## 목표

가벼운 도메인 중심 구조를 사용합니다. 프로젝트가 정말 필요로 하기 전에는 무거운 DDD를 도입하지 않습니다.

## 이유

- route 파일이 비대해지는 것을 막습니다.
- AI가 수정하는 범위를 좁힙니다.
- 테스트 대상을 작게 나눌 수 있습니다.
- API, DB, harness, UI 관심사를 분리합니다.
- worker/control-plane 확장에 대비합니다.

## Backend 구조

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

## Backend 규칙

| 폴더 | 담당 | 피해야 할 것 |
| --- | --- | --- |
| api/routes | HTTP wiring | business workflow |
| api/schemas | request/response type | persistence logic |
| core | settings, DB, logging | domain decision |
| domain | core model/rule | HTTP request handling |
| repositories | DB access | AI/tool call |
| services | use case | raw SQL 난립 |
| workers | queue/dispatch | domain parsing/generation |

## Frontend 구조

```text
apps/web/src/
  app/
  features/
  shared/
  domain/
```

## Harness 구조

```text
packages/harness/src/
  collection/
  processing/
  quality/
  providers/
  runner/
  contracts/
```

## 테스트 구조

```text
apps/api/tests/
packages/harness/tests/
apps/web/tests/
```

## AI 편집 규칙

새 abstraction을 만들기 전에 현재 파일에 책임이 섞였는지 먼저 확인합니다. 프레임워크를 invent하기 전에 책임 기준으로 분리합니다.
