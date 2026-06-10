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

## 표준 폴더 구조

프론트 문서화는 아래 구조를 표준으로 사용합니다. AI 작업자는 프론트 작업 전 이 구조에서 관련 문서를 먼저 찾고, 작업 후 Browser 검증 결과와 필요한 스크린샷을 이 구조에 맞춰 갱신합니다.

```text
artifacts/frontend-spec/
  README.md

  00-design-principles.md
  01-navigation-map.md
  02-api-interaction-map.md

  pages/
    home/
      spec.md
      screenshot.png
      states/
        empty.png
        loading.png
        error.png

    workspace/
      spec.md
      screenshot.png
      states/
        processing.png
        succeeded.png
        failed.png

    library/
      spec.md
      screenshot.png

    queue/
      spec.md
      screenshot.png

    dashboard/
      spec.md
      screenshot-kanban.png
      screenshot-list.png

  components/
    sidebar.md
    topbar.md
    input-panel.md
    result-card.md
    source-citation.md
    status-badge.md

  flows/
    submit-primary-work/
      flow.md
      01-entry.png
      02-queue.png
      03-workspace-processing.png
      04-workspace-result.png

    open-library-result/
      flow.md
      01-library.png
      02-workspace.png

  verification/
    visual-checklist.md
    browser-test-checklist.md
    api-contract-checklist.md
```

도메인별로 `input-panel`, `result-card`, `source-citation` 같은 컴포넌트 이름은 바꿀 수 있습니다. 예를 들어 YouTube 하네스는 `video-card`, `transcript-panel`을 쓰고, 주식 하네스는 `ticker-card`, `report-panel`을 쓸 수 있습니다. 하지만 페이지/컴포넌트/흐름/검증을 나누는 큰 구조는 유지합니다.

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

## 프론트 검증 강도

모든 프론트 변경마다 스크린샷과 baseline을 갱신하지 않습니다. 변경 규모에 따라 검증 강도를 선택합니다.

| 단계 | 사용 상황 | 처리 |
| --- | --- | --- |
| Quick | 작은 문구, 작은 스타일, 명백한 오타 | Browser quick check 또는 DOM 확인. 스크린샷 생략 가능 |
| Feature | 화면 구조, API 데이터 표시, 사용자 flow 변경 | 관련 page spec 확인, Browser 확인, 필요 시 screenshot 갱신 |
| Milestone | 프레임워크 전환, 주요 화면 완료, PR/세션 종료 전 | visual checklist, browser checklist, baseline screenshot 확인 또는 갱신 |

기준 화면이 바뀌었다면 반드시 의도된 변경인지 확인하고, baseline history 또는 관련 spec에 이유를 남깁니다.

## 회귀 예시

피해야 할 것:

- 사용자가 제거한 버튼을 다시 추가
- fake data를 실제 완료 결과처럼 표시
- 프레임워크 전환 중 의도 없이 layout 변경
- 내부 UUID 조각을 사용자 citation으로 표시
- 실패 job을 completed 화면에 숨김
