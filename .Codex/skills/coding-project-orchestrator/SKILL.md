---
name: coding-project-orchestrator
description: 코딩 프로젝트를 시작, 재개, 검토, 문서화, 인계할 때 사용한다. planning 문서, 리뷰 게이트, 검증, 체크포인트 흐름을 라우팅한다.
---

# Coding Project Orchestrator

## 목적

코딩 작업이 즉흥적으로 흘러가지 않도록 문서 확인, 작업 범위 설정, 구현 방식, 리뷰, 검증, 핸드오프를 묶어 관리한다.

이 스킬은 도메인 중립이다. 프로젝트별 지식은 `artifacts/planning/` 아래에 둔다.

## 시작 절차

1. `artifacts/checkpoints/current-checkpoint.md`를 읽는다.
2. `artifacts/planning/README.md`를 읽는다.
3. 사용자 요청을 분류한다.
   - 문서 정리
   - 기능 개발
   - 버그 수정
   - 코드 리뷰
   - 아키텍처 결정
   - 저장소/GitHub 운영
   - 핸드오프/checkpoint
4. 관련 planning 문서만 읽는다.
5. 작업 범위, 성공 기준, 승인 지점을 확인한다.
6. 구현 또는 문서 작업을 진행한다.

## AI-native 프로젝트 경계 확인

의미 있는 기능마다 다음을 확인한다.

- 사용자는 프론트에서 무엇을 보는가?
- Backend는 어떤 API, DB, 인증, job 상태, schema를 소유하는가?
- 판단, 수집, 생성, 외부 도구 호출은 Harness가 맡을 수 있는가?
- 오래 걸리는 실행은 Worker/Scheduler가 맡아야 하는가?
- Control Plane에서 관제, 명령, 재시도, 승인이 필요한가?
- artifact, run summary, log, verification 기록이 필요한가?

## Planning 문서 라우팅

| 작업 유형 | 먼저 읽을 문서 |
| --- | --- |
| 제품 방향 | `artifacts/planning/01-project-brief.md` |
| 아키텍처 | `artifacts/planning/02-architecture.md` |
| 데이터/API | `artifacts/planning/03-data-and-api.md` |
| 프론트 | `artifacts/planning/04-frontend-living-spec.md`, `artifacts/frontend-spec/` |
| 하네스/워커 | `artifacts/planning/05-harness-worker-and-queue.md` |
| 저장소/GitHub/CI | `artifacts/planning/06-repository-operations.md` |
| 코드 구조 | `artifacts/planning/07-code-organization.md` |
| 관제 시스템 | `artifacts/planning/08-control-plane.md` |

## 변경 체크리스트

작업 전에 다음 변경 여부를 확인한다.

- 프론트 UI
- 백엔드 API 계약
- 데이터베이스 schema
- 하네스 입출력 계약
- worker scheduling 동작
- control-plane 명령/상태
- 테스트
- 문서

## 완료 절차

1. 변경 파일과 동작을 요약한다.
2. `code-review-gate`를 실행하거나 그 기준을 적용한다.
3. 테스트 추가/수정/삭제 여부를 확인한다.
4. 테스트, lint, build 또는 가장 의미 있는 검증을 실행한다.
5. 필요하면 `artifacts/verification/`에 검증 결과를 기록한다.
6. `docs-sync-check`를 실행하거나 그 기준을 적용한다.
7. 프로젝트 상태가 바뀌었다면 `artifacts/checkpoints/current-checkpoint.md`를 갱신한다.
8. 인계가 필요하면 `artifacts/handoff.md`를 갱신한다.

## 멈춤 조건

다음 경우에는 멈추고 사용자에게 확인한다.

- 목표가 불명확하다.
- 큰 아키텍처 변경이 필요하다.
- 기존 문서/코드/테스트 삭제가 필요하다.
- 검증이 실패했고 다음 조치가 애매하다.
- 문서와 구현이 충돌한다.
- push, PR, merge, 배포, destructive Git 작업이 필요하다.
