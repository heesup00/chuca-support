# /go/ 링크 허브 — 출시 당일 할 일 2가지

`go/index.html` 스크립트 맨 위의 상수 두 개만 바꿔 커밋하면 끝입니다. 날짜로 자동 전환되지 않습니다.

1. `PT = 'PT_PLACEHOLDER'` → App Store Connect에서 캠페인 링크를 한 번 만들어 받은 실제 `pt` 값으로 교체
2. `LAUNCH = { ios: false, android: false }` → 출시 확인 후 해당 플랫폼을 `true`로 변경 (Android는 준비되면 `android: true`)
