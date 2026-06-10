# 08. Control Plane

## 목적

Control Plane은 작업을 관제하고 명령을 내리는 화면/시스템입니다.

초기에는 현재 앱 안의 대시보드일 수 있고, 나중에는 별도 프로젝트로 분리될 수 있습니다.

## 필수 개념

- WorkItem
- Job
- JobStep
- JobCommand
- Artifact
- Agent/Worker identity
- Error and retry state

## 대시보드 뷰

처음에는 다음 상태로 시작합니다.

```text
Queued
Running
Needs review
Completed
Failed
```

필요하면 list view와 kanban view를 함께 제공합니다.

## 명령 흐름

```text
사용자 액션
  -> API가 command 저장
  -> scheduler가 command 확인
  -> worker가 작업 시작/중단/재시도
  -> DB에 status 갱신
  -> frontend가 polling/SSE로 상태 수신
  -> UI가 최종 상태 확정
```

## 명령 예시

- start
- retry
- cancel
- pause
- resume
- mark_needs_review
- archive

## 관측 가능성

각 job은 최종적으로 다음을 보여줄 수 있어야 합니다.

- input
- current step
- progress
- worker
- logs
- artifacts
- error code/message
- retry count
- token/usage summary, 가능한 경우

## MVP 경계

초기 MVP의 control-plane 화면은 상태 표시만 해도 됩니다. 하지만 API와 DB 구조는 나중에 command-driven orchestration으로 확장할 수 있어야 합니다.
