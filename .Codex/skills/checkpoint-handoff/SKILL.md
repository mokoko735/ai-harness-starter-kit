---
name: checkpoint-handoff
description: 작업 종료, 새 채팅 이동, 다른 에이전트 인계, 장기 프로젝트 재개 전에 사용한다.
---

# Checkpoint Handoff

## 목적

다음 채팅, 다음 에이전트, 미래의 사람이 긴 대화 전체를 읽지 않고도 이어갈 수 있게 한다.

## 갱신 대상

- `artifacts/checkpoints/current-checkpoint.md`
- `artifacts/handoff.md`
- 필요 시 `artifacts/improvement-log.md`

## 절차

1. 완료된 일을 요약한다.
2. 끝나지 않은 일을 분리한다.
3. 다음 추천 작업을 3~5개로 정리한다.
4. 실행 명령, 포트, 환경 변수, 확인된 URL을 기록한다.
5. 실패, 주의점, 미해결 질문, 사용자 선호를 기록한다.
6. 긴 상세 설명은 반복하지 말고 관련 문서로 링크한다.

## Current Checkpoint 템플릿

```md
# Current Checkpoint

## 현재 상태

## 완료된 것

## 남은 것

## 다음 추천 작업

## 명령과 환경

## 주의
```

## Handoff 템플릿

```md
# Handoff

## 프로젝트

## 현재 상태

## 중요한 결정

## 다음 작업

## 주의
```

## 품질 기준

- 1~2분 안에 읽을 수 있어야 한다.
- 새 채팅의 첫 메시지로 붙여 넣어도 이어갈 수 있어야 한다.
- 상세 문서를 반복하지 않고 링크한다.
