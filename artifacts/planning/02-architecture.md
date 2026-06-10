# 02. 아키텍처

## 권장 형태

명확한 이유가 없다면 AI-native 프로젝트는 모노레포를 기본값으로 둡니다.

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
  artifacts/
```

## 책임 경계

| 계층 | 담당 | 피해야 할 것 |
| --- | --- | --- |
| Frontend | 사용자 입력, 상태 표시, 결과 확인 | 직접 AI/도구 실행 |
| Backend | API, DB, 인증, job 상태, 계약 | 오래 걸리는 하네스 작업 |
| Worker/Scheduler | job claim, 재시도, timeout, 동시성 | UI 로직 |
| Harness | 외부 도구, AI 호출, 파싱, 생성, 검증 | HTTP route 처리 |
| Control Plane | 관제, 명령, 승인, 로그 | 도메인 내부 실행 |

## 런타임 서비스

MVP에서는 더 적은 서비스로 시작해도 됩니다.

```text
web
api
db
worker
queue/cache, optional
```

## Docker 방향

API, DB, worker, web 구조가 어느 정도 안정되면 Docker Compose를 도입합니다.

```text
docker compose up
  -> db
  -> api
  -> worker
  -> web
```

Docker는 명령어를 없애는 도구가 아니라, 긴 명령어와 포트, 환경 변수를 반복 가능한 설정으로 저장하는 도구입니다.

## 배포 메모

- 모노레포는 배포 단위를 하나로 고정한다는 뜻이 아닙니다.
- 필요하면 web, api, worker를 각각 빌드/배포합니다.
- DB migration은 명시적으로 관리합니다.
- worker concurrency는 설정으로 조정할 수 있어야 합니다.

## 아키텍처 결정 기록

| 날짜 | 결정 | 이유 |
| --- | --- | --- |
| | | |
