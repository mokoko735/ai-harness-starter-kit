---
name: code-review-gate
description: 기능, 버그 수정, API, DB, 하네스, 프론트, 인프라 변경 후 완료 선언 전에 사용한다.
---

# Code Review Gate

## 목적

"된 것 같다"를 완료 기준으로 삼지 않는다. 버그 가능성, 계약 불일치, 테스트 누락, 문서 누락, 테스트 삭제를 점검한다.

## 실행 빈도

모든 작은 수정마다 정식 리뷰 파일을 만들 필요는 없다. 변경 규모에 따라 리뷰 강도를 조절한다.

| 단계 | 리뷰 방식 |
| --- | --- |
| Quick | 머릿속/짧은 체크로 충분하다. 오타, 작은 문구, 작은 CSS는 리뷰 파일을 생략할 수 있다. |
| Feature | 변경 파일과 위험 지점을 확인한다. API, DB, 하네스, 프론트 흐름이 바뀌면 리뷰 기준을 적용한다. |
| Milestone | `artifacts/reviews/{date}-{topic}.md`에 리뷰 기록을 남기는 것을 권장한다. PR, 배포, 세션 종료 전에는 이 수준으로 확인한다. |

중요한 것은 리뷰를 자주 하는 것이 아니라, 위험한 변경이 리뷰 없이 완료 처리되지 않는 것이다.

## 리뷰 순서

1. 변경 파일 목록을 확인한다.
2. 변경을 영역별로 분류한다.
   - frontend
   - backend
   - harness
   - worker/scheduler
   - schema
   - docs
   - infra
   - tests
3. 동작상 위험을 찾는다.
4. 테스트 추가, 수정, 삭제를 별도로 확인한다.
5. 삭제된 테스트가 있으면 이유와 대체 검증을 기록한다.
6. 발견 사항을 심각도 순으로 정리한다.
7. 반드시 수정할 문제를 수정하거나, 보류 이유를 기록한다.
8. 의미 있는 변경이면 `artifacts/reviews/{date}-{topic}.md`에 리뷰를 저장한다.

## 리뷰 질문

- API 응답과 프론트 사용 방식이 맞는가?
- DB schema와 저장 로직이 맞는가?
- raw input 보존이 필요한 경우 그 원칙을 지키는가?
- 파생 산출물이 원본 input/source까지 추적 가능한가?
- 실패 상태가 숨겨지지 않고 보이는가?
- AI/도구 출력 오류가 처리되는가?
- retry, timeout, stale running job을 고려했는가?
- 하네스 출력이 백엔드 저장 계약과 일치하는가?
- 테스트가 중요한 경계를 커버하는가?
- 테스트가 삭제되었는가?
- planning 문서 갱신이 필요한가?

## 테스트 보존 원칙

아래 테스트는 명확한 이유 없이 삭제하지 않는다.

- 요구사항을 표현하는 테스트
- 버그 재현 테스트
- API/DB/schema/pipeline 계약 테스트
- 이전 실패의 회귀 테스트
- AI가 다시 실수하기 쉬운 경계 테스트

설명 후 삭제 가능한 테스트:

- 일회성 scratch 테스트
- 잘못된 가정에 기반한 테스트
- 더 명확한 동등 테스트로 대체된 테스트
- test suite에 포함되지 않았던 파일

## 출력 템플릿

```md
# Review: {topic}

## Findings

- [severity] file:line - 설명

## Open Questions

-

## Required Fixes

-

## Test Changes

- Added:
- Modified:
- Deleted:
- Deletion reason:
- Replacement coverage:

## Verification Needed

-
```
