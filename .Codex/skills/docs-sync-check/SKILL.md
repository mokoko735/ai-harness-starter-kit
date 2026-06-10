---
name: docs-sync-check
description: API, DB schema, pipeline, frontend flow, worker, control-plane, repository operation 변경 후 구현과 문서가 맞는지 확인할 때 사용한다.
---

# Docs Sync Check

## 목적

구현과 문서가 서로 다른 말을 하지 않도록 확인한다.

## 실행 빈도

문서 동기화는 모든 작은 변경마다 무겁게 실행하지 않는다.

| 단계 | 문서 처리 |
| --- | --- |
| Quick | 문구/오타/작은 CSS처럼 계약이 바뀌지 않으면 생략 가능 |
| Feature | API, DB, 하네스 입출력, 프론트 흐름, worker 상태가 바뀌면 관련 문서 갱신 필요 여부 확인 |
| Milestone | checkpoint/handoff와 함께 planning, frontend-spec, verification 기록을 정리 |

문서 갱신이 필요하지만 즉시 하기 어렵다면 `artifacts/improvement-log.md`에 보류 항목으로 남긴다.

## 확인 절차

1. 변경 파일을 확인한다.
2. 변경 영역을 분류한다.
3. 관련 planning 문서를 찾는다.
4. 문서 갱신 필요 여부를 판단한다.
5. 안전한 작은 갱신은 바로 반영한다.
6. 보류한 문서 작업은 `artifacts/improvement-log.md` 또는 review note에 기록한다.

## 영역별 확인 문서

| 변경 영역 | 확인 문서 |
| --- | --- |
| 제품 범위 | `artifacts/planning/01-project-brief.md` |
| 아키텍처 | `artifacts/planning/02-architecture.md` |
| 데이터/API | `artifacts/planning/03-data-and-api.md` |
| 프론트 | `artifacts/planning/04-frontend-living-spec.md`, `artifacts/frontend-spec/` |
| 하네스/워커 | `artifacts/planning/05-harness-worker-and-queue.md` |
| 저장소/CI/GitHub | `artifacts/planning/06-repository-operations.md` |
| 코드 구조 | `artifacts/planning/07-code-organization.md` |
| 관제 시스템 | `artifacts/planning/08-control-plane.md` |

## 판단 규칙

- 문서가 미래 계획이면 `planned`로 둔다.
- 구현이 문서와 다르면 둘 중 하나를 수정한다.
- 확정되지 않은 아이디어를 결정처럼 쓰지 않는다.
- 사람용 planning 문서는 짧게 유지한다.
- 긴 논의는 별도 문서로 분리한다.

## 출력 템플릿

```md
# Docs Sync Check

## Checked Areas

-

## Needed Updates

-

## No Update Needed

-
```
