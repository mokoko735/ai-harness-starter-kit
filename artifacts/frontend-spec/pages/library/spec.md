# Page: Library

## 목적

완료된 결과만 보여줍니다.

## Route

- `/library`

## 데이터 의존성

| Data | API | Required |
| --- | --- | --- |
| completed work results | `GET /api/work-items?status=completed` | yes |

## 액션

| Action | Result |
| --- | --- |
| title/card click | workspace/result 열기 |

## 유지할 것

- card/title이 클릭 가능하면 별도 "열기" 버튼은 필수 아닙니다.
- queued/running/failed work를 완료 library 결과처럼 보여주지 않습니다.
