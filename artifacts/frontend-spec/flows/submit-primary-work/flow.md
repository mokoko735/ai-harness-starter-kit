# Flow: Submit Primary Work

## 목표

사용자가 새 WorkItem을 만들고 처리하거나 queue에 넣습니다.

## 단계

| Step | Actor | Action | Expected UI |
| --- | --- | --- | --- |
| 1 | user | primary input 입력 | default page |
| 2 | frontend | create API 호출 | loading |
| 3 | backend | WorkItem queued 저장 | queue/dashboard 갱신 |
| 4 | worker | 작업 처리 | running state |
| 5 | worker | 결과 저장 | completed state |
| 6 | user | 결과 열기 | workspace |

## 실패 경로

- invalid input
- API failure
- worker failure
- AI/tool output failure
- timeout

## 검증

- WorkItem이 생성됩니다.
- completed 전에는 library에 표시되지 않습니다.
- 실패가 사용자에게 보입니다.
