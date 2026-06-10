# 06. 저장소 운영

## 저장소 전략

초기 AI-native 제품은 모노레포를 기본값으로 둡니다.

이유:

- frontend/backend/harness 계약이 함께 바뀝니다.
- AI와 사람이 전체 맥락을 보기 쉽습니다.
- 하나의 PR에서 계약과 구현을 함께 확인할 수 있습니다.
- 나중에도 Docker image는 분리할 수 있습니다.

## 브랜치 전략

- `main`: 안정 기준
- `codex/*`: Codex 작업 브랜치
- `feature/*`: 기능 작업
- `fix/*`: 버그 수정
- `docs/*`: 문서 전용 변경

## 커밋 규칙

- 커밋은 한 가지 목적에 집중합니다.
- 테스트 또는 검증 결과를 남깁니다.
- 테스트를 함부로 삭제하지 않습니다.
- 계약이 바뀌면 문서를 갱신합니다.

## 작업 리듬

GitHub 작업은 너무 잘게 하지 않습니다. 로컬 작업과 원격 공유 단위를 구분합니다.

| 작업 | 권장 시점 |
| --- | --- |
| local commit | 의미 있는 작업 단위 완료 후 |
| push | 세션 종료 전, 사용자 확인 가능한 상태, 또는 백업이 필요한 시점 |
| PR | 기능 묶음이 끝나고 리뷰/검증이 가능한 시점 |
| merge/deploy | 테스트와 리뷰가 끝난 뒤 사용자 승인 후 |

작은 Quick 변경마다 push/PR을 만들 필요는 없습니다. 대신 Milestone 단계에서는 변경 묶음을 정리하고 검증 증거를 확인합니다.

## GitHub 규칙

다음은 먼저 확인합니다.

- remote repository 생성
- push
- PR 생성
- merge
- branch 삭제

## CI/CD 방향

path 기준으로 CI를 나눌 수 있습니다.

- web build/tests
- API tests/migrations
- harness contract tests
- docs checks

## Docker 방향

최종적으로 Docker Compose가 다음을 실행하게 합니다.

```text
db
api
worker
web
```

빠른 반복 개발을 위한 local command 실행 방식도 유지합니다.
