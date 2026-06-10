# 03. 데이터와 API

## 핵심 데이터 개념

여러 화면과 실행 흐름을 연결하는 단위로 `WorkItem`을 사용합니다.

권장 필드:

| 필드 | 목적 |
| --- | --- |
| id | 안정적인 식별자 |
| title | 사용자에게 보이는 제목 |
| input_type | url, file, ticker, topic, command 등 |
| input_payload | 원본 입력 |
| work_type | 처리 종류 |
| status | queued/running/needs_review/completed/failed/archived |
| assigned_agent | 담당 하네스/에이전트 |
| current_job_id | 현재 실행 job |
| result_ref | 완료 결과 참조 |
| created_at | 생성 시각 |
| updated_at | 마지막 갱신 시각 |
| completed_at | 완료 시각 |

## Job과 Step 모델

실행 시도는 job으로 관리합니다.

```text
WorkItem
  -> Job
    -> JobStep[]
```

권장 job 상태:

```text
queued
running
retry_waiting
needs_review
succeeded
failed
cancelled
```

## API 표

| Method | Path | 목적 | 입력 | 출력 |
| --- | --- | --- | --- | --- |
| POST | `/api/work-items` | queued 작업 생성 | 작업 입력 | work item |
| GET | `/api/work-items` | 작업 목록 조회 | filters | list |
| GET | `/api/work-items/{id}` | 작업 상세 조회 | id | item |
| POST | `/api/work-items/{id}/commands` | start/retry/cancel/archive | command | command result |
| GET | `/api/work-items/{id}/result` | 완료 결과 조회 | id | result |
| GET | `/api/jobs/{id}` | job 상태 조회 | id | job |
| GET | `/api/dashboard` | 관제 화면 데이터 조회 | filters | grouped work |

## 계약 규칙

- API 응답은 안정적이고 타입화되어야 합니다.
- Frontend가 숨겨진 DB 상태를 추론하지 않게 합니다.
- 실패 상태에는 이해 가능한 error code와 message가 있어야 합니다.
- 완료 결과는 입력/source artifact로 추적 가능해야 합니다.
- UI citation에 표시되는 ID는 가능하면 사람이 이해할 수 있는 번호를 사용합니다.

## 열린 질문

-
