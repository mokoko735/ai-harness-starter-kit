# 04. Frontend Living Spec

## 목적

프론트 작업은 사용자의 의도와 시각 일관성을 지켜야 합니다. 코드만 읽고 화면을 머릿속으로 추론하는 방식에 의존하지 않습니다.

`artifacts/frontend-spec/`는 다음을 관리합니다.

- 페이지 명세
- 컴포넌트 명세
- 사용자 흐름 명세
- 기준 스크린샷
- 상태별 스크린샷
- Browser 검증 체크리스트

## 필수 페이지

프로젝트 도메인에 맞게 이름은 바꿉니다.

```text
home
queue
dashboard
library
workspace/result
```

## 기준 화면 규칙

스크린샷은 검증된 뒤에만 baseline이 됩니다.

baseline이 바뀌면 다음을 기록합니다.

- 날짜
- 파일
- 이유
- 의도된 변경인지 여부

## Browser 검증 규칙

프론트 변경 후 다음을 확인합니다.

- route가 열리는가
- sidebar/topbar layout이 유지되는가
- 주요 action이 동작하는가
- loading/empty/error 상태가 있는가
- API 데이터가 올바르게 렌더링되는가
- 제거했던 버튼/텍스트가 다시 생기지 않았는가
- 스크린샷이 baseline과 큰 틀에서 일치하는가

## 회귀 예시

피해야 할 것:

- 사용자가 제거한 버튼을 다시 추가
- fake data를 실제 완료 결과처럼 표시
- 프레임워크 전환 중 의도 없이 layout 변경
- 내부 UUID 조각을 사용자 citation으로 표시
- 실패 job을 completed 화면에 숨김
