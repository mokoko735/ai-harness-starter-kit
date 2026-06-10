# Page: Home

## 목적

새 WorkItem을 시작합니다.

## Route

- `/`

## 데이터 의존성

| Data | API | Required |
| --- | --- | --- |
| 초기 데이터 없음 | 없음 | no |

## 레이아웃 계약

- Sidebar/topbar는 앱 프레임과 일관되게 유지합니다.
- Main 영역은 하나의 primary input에 집중합니다.
- 명시적으로 요청받지 않은 preview를 추가하지 않습니다.

## 액션

| Action | UI | API | Success | Failure |
| --- | --- | --- | --- | --- |
| 작업 생성 | primary input submit | `POST /api/work-items` | queue item 생성 | error state |

## 상태

- default
- loading
- error

## 유지할 것

- 하나의 명확한 primary action.
- submit 후 fake completed result를 보여주지 않습니다.
