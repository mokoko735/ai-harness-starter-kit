# 05. 하네스, 워커, 큐

## 목적

workflow가 안정되면 오래 걸리는 AI/도구 작업은 하나의 blocking API 요청 안에 두지 않습니다.

## 권장 흐름

```text
Frontend
  -> API가 WorkItem과 Job 생성
  -> DB에 status=queued 저장
  -> Worker가 queued job claim
  -> Harness가 수집/분석/생성 실행
  -> Worker가 step, artifact, result, error 저장
  -> Frontend가 polling 또는 SSE로 상태 확인
```

## Worker Scheduler 책임

- queued job claim
- running 표시
- 동시 실행 수 제한
- 단계 실행
- 진행률 저장
- 안전한 실패 재시도
- stale running job 복구
- cancel/pause command 반영

## Executor 책임

- 외부 도구 호출
- `codex exec` 같은 AI command provider 호출
- structured output 검증
- artifact 작성
- summary와 error 반환

## MVP 큐

처음에는 PostgreSQL만으로도 충분할 수 있습니다.

```text
jobs table
  status
  locked_by
  locked_until
  retry_count
  priority
```

동시성, 처리량, retry 복잡도가 커질 때 Redis/Celery/RQ/Arq 같은 큐로 확장합니다.

## Codex Exec 메모

`codex exec`는 로컬 CLI 프로세스로 실행됩니다. 파일 접근과 명령 실행은 local/worker 머신에서 일어나고, 모델 추론은 OpenAI 원격 모델을 사용합니다.

사용 후보:

- 구조화 번역
- 요약
- 코드 리뷰
- 로그 분석
- 리포트 생성

권장:

- 명확한 prompt
- output schema
- JSON 검증
- parse/capacity 실패 시 retry
- 초기에는 낮은 concurrency
