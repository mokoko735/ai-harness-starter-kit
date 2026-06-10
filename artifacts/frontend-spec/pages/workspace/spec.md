# Page: Workspace

## 목적

하나의 완료 또는 처리 중인 WorkItem을 상세히 확인합니다.

## Route

- `/workspace/:id`

## 데이터 의존성

| Data | API | Required |
| --- | --- | --- |
| work item | `GET /api/work-items/{id}` | yes |
| result | `GET /api/work-items/{id}/result` | completed일 때 |

## 레이아웃 계약

도메인에 맞게 조정하되 다음 구분은 명확히 유지합니다.

- 대상/source 정보
- 생성된 결과
- 근거/source reference
- 처리 상태

## 유지할 것

- 결과 문장은 가능하면 근거와 연결합니다.
- evidence citation은 사람이 읽을 수 있어야 합니다.
- failed/processing 상태를 completed result처럼 보이게 하지 않습니다.
