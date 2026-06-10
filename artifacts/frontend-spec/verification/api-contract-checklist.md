# API 계약 검증 체크리스트

프론트가 API 응답을 올바르게 사용하고 있는지 확인할 때 사용합니다.

## 응답 구조

- 페이지가 사용하는 필드가 API 응답에 존재하는가?
- optional 필드를 없을 수 있는 값으로 처리하는가?
- status 값이 프론트와 백엔드에서 같은 의미로 쓰이는가?
- 내부 ID를 사용자에게 그대로 노출하지 않는가?

## 상태 처리

- API 요청 중 loading 상태가 표시되는가?
- 빈 배열 또는 null 결과가 empty 상태로 처리되는가?
- API 실패가 error 상태로 표시되는가?
- failed job이 library completed result로 섞이지 않는가?

## 액션 처리

- submit 후 성공/실패 동작이 명확한가?
- start/retry/cancel 같은 command가 서버 응답을 기다리는가?
- optimistic UI를 쓰는 경우 실패 시 되돌릴 수 있는가?
- 장기 작업은 polling 또는 SSE 같은 상태 갱신 방식과 연결되는가?

## 결과 화면

- 완료 결과는 원본 WorkItem 또는 Job과 연결되는가?
- 생성된 문장이나 분석 결과가 source/evidence와 연결되는가?
- citation label은 사람이 이해할 수 있는 값인가?
- source/evidence 클릭 시 의도한 항목으로 이동하거나 하이라이트되는가?

