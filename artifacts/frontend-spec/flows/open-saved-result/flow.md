# Flow: Open Saved Result

## 목표

사용자가 Library에서 완료 결과를 엽니다.

## 단계

| Step | Actor | Action | Expected UI |
| --- | --- | --- | --- |
| 1 | user | Library 열기 | completed result list |
| 2 | user | card/title click | workspace route |
| 3 | frontend | result API load | loading 후 detail |

## 검증

- Library에는 completed result만 있습니다.
- card/title click이 올바르게 이동합니다.
- Workspace가 result와 evidence를 보여줍니다.
