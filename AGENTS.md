# 프로젝트 하네스 가이드

이 프로젝트는 가벼운 AI 하네스를 사용합니다. 이 하네스는 Superpowers나 다른 코딩 방법론 플러그인을 대체하지 않습니다. 대신 프로젝트 기억, 문서 라우팅, 리뷰 게이트, 검증 기록, 핸드오프 구조를 제공합니다.

## 핵심 규칙

구현을 시작하기 전에 현재 작업과 관련된 planning 문서만 읽습니다. 모든 긴 문서를 기본으로 다 읽지 않습니다.

기본 시작 순서:

1. `artifacts/checkpoints/current-checkpoint.md`를 읽습니다.
2. `artifacts/planning/README.md`를 읽습니다.
3. 작업과 관련된 planning 문서를 선택합니다.
4. `.Codex/skills`에서 적절한 스킬을 사용합니다.
5. 구현, 리뷰, 검증, 문서 갱신, 체크포인트를 순서대로 진행합니다.

## 게이트 강도 선택

리뷰, 문서 동기화, 프론트 스크린샷, checkpoint, GitHub 작업을 모든 작은 변경마다 강제하지 않습니다. 변경 규모와 위험도에 따라 아래 세 단계 중 하나를 선택합니다.

| 단계 | 사용 상황 | 필요한 처리 |
| --- | --- | --- |
| Quick | 오타, 작은 문구, 사소한 CSS, 작은 문서 정리 | 빠른 수정, 간단 확인. 별도 리뷰 파일/스크린샷/checkpoint는 생략 가능 |
| Feature | API, DB, 하네스 입출력, 프론트 화면, 사용자 흐름이 바뀌는 기능 단위 | 관련 테스트 또는 검증, docs sync 고려, 필요한 경우 review 기록 |
| Milestone | 여러 변경이 묶인 작업 종료, 세션 종료, PR 전, 배포 전 | 전체 리뷰, 테스트/lint/build, 프론트 baseline 확인, checkpoint/handoff, GitHub 작업 |

작업 중에는 속도를 위해 Quick 또는 Feature 수준으로 진행할 수 있습니다. 단, 완료 보고나 push/PR 전에는 Milestone 수준의 정리를 수행합니다.

## AI-native 책임 경계

코드가 어디에 들어갈지 판단할 때 아래 경계를 사용합니다.

| 계층 | 담당 | 피해야 할 것 |
| --- | --- | --- |
| Frontend | 사용자 입력, 상태 표시, 결과 확인 | 직접 AI 실행, DB 상태 추론 |
| Backend | API, 저장/조회, 인증, job 상태, 계약 | 긴 판단/실행 로직 직접 보유 |
| Harness | 수집, 판단, 생성, 외부 도구 호출, 검증 | UI 렌더링, route 처리 |
| Worker/Scheduler | job claim, 재시도, 동시성, timeout 복구 | 제품 UI 판단 |
| Control Plane | 명령, 승인, 관제, 로그, 재시도 | 도메인 실행 내부 로직 |

초기 MVP에서는 Backend가 하네스를 inline으로 실행할 수 있습니다. 하지만 오래 걸리는 AI/도구 실행은 workflow가 안정되면 worker/scheduler로 분리합니다.

## 자연어 라우팅

사용자가 다음처럼 말하면 `coding-project-orchestrator`를 우선 사용합니다.

- "다음 작업 시작하자"
- "계속 진행해"
- "이제 뭐가 남았지?"
- "코드 리뷰해줘"
- "핸드오프 만들어줘"
- "이걸 재사용 가능하게 정리해줘"
- "문서와 구현이 맞는지 확인해줘"

## 사람 승인 필요

다음 작업은 먼저 확인합니다.

- 문서, 테스트, 사용자 변경 삭제
- 큰 저장소 구조 변경
- Git 브랜치 생성/삭제
- push, PR 생성, merge, 배포
- credential 또는 운영 설정 변경
- 파괴적인 명령 실행

## 문서 기록 규칙

- 중요한 결정은 `artifacts/planning/` 또는 `artifacts/improvement-log.md`에 남깁니다.
- 현재 상태는 `artifacts/checkpoints/current-checkpoint.md`에 남깁니다.
- 새 채팅 인계 내용은 `artifacts/handoff.md`에 남깁니다.
- 리뷰 결과는 `artifacts/reviews/`에 남깁니다.
- 테스트와 검증 증거는 `artifacts/verification/`에 남깁니다.
- 프론트 기준 화면은 `artifacts/frontend-spec/`에 남깁니다.

## 완료 기준

다음이 확인되기 전에는 완료라고 말하지 않습니다.

- 테스트 또는 적절한 검증을 수행했습니다.
- 코드 리뷰 게이트를 고려했습니다.
- 문서 동기화 필요 여부를 확인했습니다.
- 프로젝트 상태가 의미 있게 바뀌었다면 checkpoint 또는 handoff를 갱신했습니다.

작은 Quick 변경은 위 항목을 모두 파일로 남길 필요는 없습니다. 대신 어떤 검증을 생략했는지 판단할 수 있어야 합니다.
