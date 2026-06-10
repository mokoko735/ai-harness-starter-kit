# API Interaction Map

## 목적

어떤 페이지가 어떤 API를 호출하고, 어떤 상태를 처리해야 하는지 기록합니다.

## 표

| Page/Flow | API | Trigger | 성공 UI | 실패 UI |
| --- | --- | --- | --- | --- |
| Home submit | `POST /api/work-items` | 사용자 입력 제출 | queued item | error message |
| Queue load | `GET /api/work-items?status=queued` | page load | list | empty/error |
| Dashboard load | `GET /api/dashboard` | page load/poll | grouped cards | error |
| Library load | `GET /api/work-items?status=completed` | page load | result list | empty/error |
| Workspace load | `GET /api/work-items/{id}/result` | route open | result detail | error |

## 상태 요구사항

API 기반 페이지는 다음 상태를 정의해야 합니다.

- loading
- empty
- success
- error
- retry, 필요한 경우
