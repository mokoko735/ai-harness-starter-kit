# Browser 테스트 체크리스트

의미 있는 프론트 변경 후 실행합니다.

## 페이지 확인

- Home이 열린다.
- Queue가 열린다.
- Dashboard가 열린다.
- Library가 열린다.
- 알려진 item으로 Workspace가 열린다.

## 상호작용 확인

- Primary submit action이 동작한다.
- Queue start/retry action이 동작하거나 예상 placeholder를 보여준다.
- Dashboard card/modal interaction이 동작한다.
- Library card/title이 Workspace를 연다.
- 구현된 경우 evidence citation click이 source를 highlight/scroll한다.

## 시각 확인

- Sidebar/topbar frame이 일관된다.
- Button text가 어색하게 줄바꿈되지 않는다.
- Text가 container를 넘치지 않는다.
- 제거했던 버튼이 다시 생기지 않았다.
- Loading/empty/error 상태가 보인다.

## 증거

기록할 것:

- 확인한 URL
- 사용한 command/server
- 캡처한 screenshot
- 발견한 실패
