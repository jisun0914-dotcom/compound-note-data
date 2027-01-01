# compound-note-data

`복리노트` 앱(APK·미니앱)의 `지표` 탭이 읽어 가는 **공개 시장 지표 피드**입니다.
개인 자산·보유 수량·계좌 금액·입출금 내역은 이 저장소에 **전혀 들어 있지 않습니다**. 공개 시장 숫자만 있습니다.

- 피드 주소 (GitHub Pages): `https://jisun0914-dotcom.github.io/compound-note-data/indicators.json`
- 파일: `indicators.json` 하나 (`.nojekyll` 로 Jekyll 변환 없이 그대로 서빙)

## `indicators.json` 스키마 (schemaVersion 1)

| 키 | 타입 | 화면에서 쓰는 곳 | 설명 |
|---|---|---|---|
| `schemaVersion` | number | — | 지금은 `1` |
| `updatedAt` | string | 지표 탭 맨 위 `#mkt-updated` | 그대로 표시. `"2026.12.31 미국 장 마감"` 처럼 점 표기. `"2026-12-31 미국 장 마감"`(하이픈)으로 넣어도 점 표기로 바꿔 표시됨 |
| `updatedDateShort` | string | 하단 출처 줄 `지표:` | `"12-31 미국 장 마감"` (없으면 `updatedAt` 에서 자동 생성) |
| `qqq.price` | number | QQQ 카드 `$662.52` | QQQ 종가(달러) |
| `qqq.ma60` / `qqq.pct60` | number | `평균 $680.05` / `-2.58%` | 60일선과 이격도(%) — 부호 있는 숫자 |
| `qqq.ma120` / `qqq.pct120` | number | `평균 $698.34` / `-5.13%` | 120일선과 이격도(%) |
| `qqq.ma200` / `qqq.pct200` | number | `note` 안 `{ma200}`·`{pct200}` | 200일선과 이격도(%) |
| `qqq.high52w` / `qqq.pctHigh52w` | number | `note` 안 `{high52w}`·`{pctHigh52w}` | 52주 고점과 그 대비(%) |
| `qqq.badge` | string | QQQ 카드 오른쪽 배지 | 예: `"120일선 -5%↓ · 분할매수"` |
| `qqq.badgeAlert` | boolean(선택) | 배지 색 | `true`(기본)=빨강, `false`=회색 |
| `qqq.note` | string | QQQ 카드 아래 설명 줄 | `{price}` `{ma60}` `{pct60}` `{ma120}` `{pct120}` `{ma200}` `{pct200}` `{high52w}` `{pctHigh52w}` 토큰은 숫자로 자동 치환됨. 토큰 없이 완성 문장으로 넣어도 그대로 표시 |
| `fearGreed.score` | number | 공포·탐욕 `41` | 0~100 |
| `fearGreed.badge` | string | `공포 · 하락 중` | 등급 문구 |
| `fearGreed.badgeAlert` | boolean(선택) | 배지 색 | 기본 `true`(빨강) |
| `fearGreed.pinLeft` | number | 게이지 핀 | `점수` 그대로(%) — `41` → `left:41%` |
| `vix.value` | number | VIX `17.69` | 소수 2자리로 표시 |
| `vix.changePct` | number | VIX `+5.17%` | 전일 대비 % (부호 있음) |
| `vix.badge` / `vix.badgeAlert` | string / boolean(선택) | VIX 배지 | `badgeAlert` 기본 `false`(회색) |
| `vix.pinLeft` | number | VIX 게이지 핀 | 30(0%) ~ 20(50%) ~ 15(83.9%) 선형 보간, 2~98 클램프 |
| `us10y.value` | number | 미국채 10년 `5.21%` | 소수 2자리 + `%` |
| `us10y.changeBp` | number | `+15bp` | 전일 대비 bp (부호 있음) |
| `us10y.badge` / `us10y.badgeAlert` | string / boolean(선택) | 미국채 배지 | `badgeAlert` 기본 `false`(회색) |
| `us10y.pinLeft` | number | 미국채 게이지 핀 | 4.0%(10%) ~ 4.5%(40%) ~ 5.0%(75%) ~ 5.5%(95%) 선형 보간, 2~98 클램프 |
| `usdkrw.value` | number | 출처 줄 `환율: 1,325.9원` | 천 단위 쉼표, 소수 1~2자리 |
| `usdkrw.note` | string | 출처 줄 `(12-31 종가)` | 괄호 안 문구 |

앱은 `indicators.json` 을 읽어 위 값만 바꾸고, **`잔고: 12-25 캡처` 등 개인 영역 문구와 다른 탭은 건드리지 않습니다.**
JSON 전체가 유효할 필요는 없고, 있는 키만 반영합니다(없는 값은 이전 값 유지).

## 갱신 방법

1. 이 저장소를 `main` 브랜치로 클론한 폴더에서 `indicators.json` 의 숫자·문구를 고친다 (예: `/workspace/compound-note-data`).
2. 커밋 후 `git push origin main`. GitHub Pages 가 1~2분 안에 새 파일을 서빙한다.
3. `curl -sS "https://jisun0914-dotcom.github.io/compound-note-data/indicators.json?t=$(date +%s)"` 로 바뀐 값 확인.

앱(복리노트 APK v1.0.4+)은 열릴 때와 `지표` 탭에 들어올 때(60초 쿨다운) 이 주소를 `?t=<timestamp>` 로 불러와 화면을 갱신하고,
성공한 JSON 은 기기에 `localStorage['compound_note_indicators_cache_v1']` 로 캐시합니다. 오프라인이면 캐시(없으면 앱에 내장된 값)를 그대로 보여 줍니다.

> 개인 정보(보유 종목·수량·평가금액·계좌번호·입출금 기록·캡처·API 키)는 절대 이 저장소에 넣지 마세요. 이 파일·저장소는 공개입니다.
