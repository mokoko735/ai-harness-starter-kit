# Page: Queue

## 목적

나중에 처리하거나 곧 실행할 작업을 보여줍니다.

## Route

- `/queue`

## 데이터 의존성

| Data | API | Required |
| --- | --- | --- |
| queued work items | `GET /api/work-items` | yes |

## 액션

| Action | API | Result |
| --- | --- | --- |
| start | `POST /api/work-items/{id}/commands` | running 또는 queued-for-worker로 변경 |
| remove/archive | `POST /api/work-items/{id}/commands` | queue에서 제거 |

## 유지할 것

- 작업 시작을 완료 처리로 오해하게 만들지 않습니다.
- 처리가 시작되어도 작업은 페이지에 남아 상태를 보여줄 수 있습니다.
