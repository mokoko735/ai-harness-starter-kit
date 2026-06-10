# 재사용 가능 내용 선별 기록

작성일: 2026-06-10

## 추출 원본

원본 프로젝트:

```text
D:\program_develop\youtube-knowledge-system
```

원본 프로젝트에는 YouTube 자막 처리라는 도메인 전용 내용과, AI-native 프로젝트 운영에 반복 사용할 수 있는 내용이 함께 들어 있었습니다. 이 문서는 둘을 분리해서 기록합니다.

## 그대로 재사용 가능한 것

다음 내용은 YouTube, 주식 분석, 리서치 자동화, 문서 처리 등 여러 AI 주도 프로젝트에 그대로 재사용할 수 있습니다.

| 원본 | 재사용 가치 |
| --- | --- |
| `.Codex/skills/coding-project-orchestrator` | planning, 리뷰, 검증, checkpoint로 작업을 라우팅 |
| `.Codex/skills/code-review-gate` | 완료 전 리뷰와 테스트 삭제 방지 |
| `.Codex/skills/docs-sync-check` | 구현과 문서의 불일치 방지 |
| `.Codex/skills/checkpoint-handoff` | 긴 작업을 다음 채팅으로 이어갈 수 있게 정리 |
| `artifacts/planning/10-ai-native-project-pattern.md` | Frontend/Backend/Harness/Control Plane 책임 경계 |
| `artifacts/planning/09-code-organization.md` | 가벼운 도메인 중심 코드 구조 |
| `artifacts/planning/07-repository-operations.md` | 모노레포, Docker, GitHub, worker 방향 |
| `frontend-design/10-frontend-living-spec-and-visual-baseline.md` | 시각 기준 화면과 Browser 테스트 규칙 |

## 일반화해서 재사용할 것

| 원본 아이디어 | 일반화한 개념 |
| --- | --- |
| YouTube 작업 대기 목록 | 범용 `WorkItem` queue |
| YouTube 라이브러리 | 완료 결과 library |
| YouTube 대시보드 | job/control-plane dashboard |
| 자막 근거 인덱스 | source/evidence citation model |
| 자막 처리 job | long-running worker job |
| Codex command 번역 | AI command provider execution |

## 코어 키트에서 제외할 도메인 전용 내용

다음은 범용 스타터 키트가 아니라 프로젝트별 하네스에 둡니다.

- yt-dlp 메타데이터 탐색
- VTT/json3/srv1/ttml 같은 자막 포맷
- transcript segment schema
- YouTube 썸네일/채널 메타데이터
- 영상 작업 화면 세부 UI
- 자막 번역 세부 절차
- 영상 자막에 묶인 processed output

## 결정

스타터 키트에는 YouTube 전용 구현 코드를 넣지 않습니다. 대신 다음을 포함합니다.

- 재사용 가능한 스킬
- planning 템플릿
- 프론트 시각 기준 구조
- 리뷰/검증 템플릿
- AI-native 아키텍처 경계
- worker/scheduler/control-plane 개념

각 새 도메인은 다음을 직접 채웁니다.

- 제품 개요
- 도메인 엔티티
- API schema
- 하네스 pipeline
- 프론트 페이지
- 기준 스크린샷
- 운영 명령어
