# Page: Dashboard

## 목적

작업을 관제하고 운영 명령을 내립니다.

## Route

- `/dashboard`

## 필수 뷰

- Kanban
- List, 선택이지만 권장

## 컬럼

- Queued
- Running
- Needs review
- Completed
- Failed

## 액션

| Action | Meaning |
| --- | --- |
| card click | 상태 상세 modal 열기 |
| card drag | 서버 command 요청 후 상태 확정 대기 |
| retry | retry command 등록 |
| cancel | cancel command 등록 |

## 유지할 것

- Drag 결과를 서버 확인 전 최종 상태로 취급하지 않습니다.
- Failed job은 반드시 보이게 둡니다.
