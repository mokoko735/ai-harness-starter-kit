# Frontend Spec

이 폴더는 프론트 작업의 시각/상호작용 계약입니다.

AI 주도 개발 중 UI가 의도와 달라지는 것을 막기 위해 사용합니다.

## 표준 작성 구조

프론트 스펙은 아래 구조를 표준으로 작성합니다. 새 프로젝트에 이 키트를 적용할 때도 이 구조를 먼저 만들고, 도메인에 맞춰 page, component, flow 이름만 바꿉니다.

`pages/`, `components/`, `flows/`, `verification/` 네 축은 유지합니다.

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

## 도메인별 치환 예시

YouTube 프로젝트라면 아래처럼 컴포넌트와 flow 이름을 바꿀 수 있습니다.

```text
components/
  video-card.md
  transcript-panel.md
  summary-citation.md
  toggle-switch.md
  job-status-card.md

flows/
  add-youtube-url/
  open-library-result/
```

주식 하네스라면 아래처럼 바꿀 수 있습니다.

```text
components/
  ticker-card.md
  report-panel.md
  source-citation.md
  risk-badge.md

flows/
  submit-ticker-analysis/
  open-library-report/
```

이름은 바꿔도 되지만 `spec.md`, `flow.md`, `screenshot*.png`, `states/`, `verification/` 구조는 유지합니다.

## 규칙

프론트 변경은 관련 spec, Browser 동작, 시각 baseline을 확인한 뒤에만 완료로 봅니다.

## 작성 순서

1. `00-design-principles.md`에 제품의 시각 원칙을 적습니다.
2. `01-navigation-map.md`에 주요 페이지와 route를 적습니다.
3. `02-api-interaction-map.md`에 페이지별 API 호출과 상태를 적습니다.
4. `pages/{page}/spec.md`를 작성합니다.
5. 주요 공통 UI는 `components/{component}.md`에 작성합니다.
6. 버튼 클릭, 제출, 결과 열기 같은 흐름은 `flows/{flow}/flow.md`에 작성합니다.
7. 화면이 실제로 구현되고 검증되면 `screenshot.png` 또는 상태별 스크린샷을 저장합니다.
