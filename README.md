# AI 하네스 스타터 키트

AI 주도 소프트웨어 개발을 반복 가능하게 만들기 위한 범용 프로젝트 하네스입니다.

이 키트는 YouTube Knowledge System 프로젝트에서 추출했지만, 특정 도메인에 묶이지 않도록 정리했습니다. 다음 요소가 필요한 새 프로젝트에 복사해서 사용할 수 있습니다.

- 프론트엔드 제품 화면
- 백엔드 API와 저장소
- 하네스/워커 실행
- AI 또는 외부 도구 호출
- 작업 관제 대시보드
- 지속적으로 관리되는 계획, 리뷰, 검증, 핸드오프 문서

## 이 키트가 해결하려는 문제

AI 코딩은 결정과 이유가 채팅에만 남으면 금방 추적하기 어려워집니다. 이 키트는 사람과 AI가 같은 기준으로 일할 수 있도록 다음 구조를 제공합니다.

- 프로젝트 의도를 어디서 읽을지
- 아키텍처 결정을 어디에 기록할지
- Frontend, Backend, Harness, Control Plane 책임을 어떻게 나눌지
- 프론트 디자인을 기준 스크린샷으로 어떻게 유지할지
- 완료 선언 전에 어떻게 리뷰할지
- 테스트를 함부로 삭제하지 않도록 어떻게 관리할지
- 다음 채팅이나 다음 작업자에게 어떻게 인계할지

## 권장 프로젝트 형태

새 프로젝트 루트에 이 키트를 복사한 뒤 `artifacts/` 아래 템플릿을 채웁니다.

```text
project-root/
  AGENTS.md
  .Codex/
    skills/
      coding-project-orchestrator/
      code-review-gate/
      docs-sync-check/
      checkpoint-handoff/

  artifacts/
    planning/
    frontend-spec/
    checkpoints/
    reviews/
    verification/
    handoff.md
    improvement-log.md
```

구현 코드가 들어가는 프로젝트라면 다음과 같은 AI-native 모노레포 구조를 권장합니다.

```text
project-root/
  apps/
    web/
    api/
  packages/
    harness/
    shared-contracts/
  infra/
  scripts/
```

처음부터 모든 폴더를 만들 필요는 없습니다. 중요한 것은 폴더 이름이 아니라 책임 경계입니다.

## 사용 방법

1. 이 키트 전체를 새 프로젝트 루트에 복사합니다.
2. `artifacts/planning/01-project-brief.md`를 채웁니다.
3. 아키텍처, API, 프론트, 하네스, 운영 템플릿을 프로젝트에 맞게 수정합니다.
4. 프로젝트 루트에 `AGENTS.md`를 유지합니다.
5. Codex나 다른 코딩 에이전트에게 `coding-project-orchestrator`를 기준으로 시작하라고 지시합니다.
6. 기능 단위가 끝날 때마다 리뷰, 검증, 문서 동기화, 체크포인트 흐름을 실행합니다.

## 재사용 가능한 것

다음은 프로젝트마다 거의 그대로 재사용합니다.

- `.Codex/skills/*`
- `AGENTS.md`
- `artifacts/planning` 템플릿
- `artifacts/frontend-spec` 템플릿
- 리뷰/검증 템플릿
- 체크포인트/핸드오프 형식

다음은 프로젝트마다 반드시 바꿉니다.

- 제품 목표
- 도메인 스키마
- API 계약
- 하네스 내부 파이프라인
- 프론트 페이지 이름과 기준 스크린샷
- 배포/운영 환경

## GitHub 관리 전략

이 폴더는 독립 Git 저장소로 관리하도록 설계했습니다.

```powershell
cd D:\program_develop\ai-harness-starter-kit
git init
git add .
git commit -m "Initial reusable AI harness starter kit"
```

GitHub에는 우선 private repository로 올리는 것을 권장합니다. 실제 프로젝트에 복사해서 사용한 뒤, 공통 규칙이 안정되면 공개 여부를 다시 판단합니다.
