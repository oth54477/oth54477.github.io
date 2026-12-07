# th-oh.site — 디자인 시스템 (2026-12-07 재구축)

원본 하나가 화면과 인쇄(A4 PDF)를 모두 낸다. 이전의 「다크 단일 테마 + 앰버」 체계(796fc33·3b9a339 까지의 index.html)는 폐기했다.

## 구조

- `index.html` 은 **생성물**이다. 직접 고치지 않는다.
  - 생성기: `포트폴리오/rebuild/build.py` → `rebuild/out/index.html` → 이 폴더로 복사.
  - 화면 원본: `포트폴리오/rebuild/d/apple-emil.html` (apple 「한 장 한 숫자」 시안 + emil 인터랙션)
  - 내용·인쇄 정본: `채용/마스터/오태훈-포트폴리오-A4.html`
- CSS 는 매체로 갈린다. 시안 CSS 전체가 `@media screen`, A4 CSS 전체가 `@media print`. 같은 클래스명(`.lede` `.contact` `.stack` `.sub` `.tags` …)이 두 체계에 있어도 서로 닿지 않는다.
- 사례 7개의 펼침 패널 내용 = A4 사례 마크업 원문(단일 출처). 화면 스타일은 `.panel …` 범위로만 입힌다.
- A4 표지는 `.print-only` 로 본문 맨 앞(화면에서 숨김). 공개본은 표지에서 **전화번호 줄을 뺀다**(사용자 결정 12-07, `build.py --phone` 이면 포함).
- `portfolio.pdf` = 이 `index.html` 의 인쇄 결과(헤드리스 Chromium, `preferCSSPageSize`). A4 마스터 PDF 와 전화번호 줄 외 동일해야 한다.

## 화면 (screen)

| 토큰 | 값 |
|---|---|
| 배경 | `#ffffff`, 구역 배경 `#f5f5f7` |
| 글자 | `#1d1d1f` / 보조 `#6e6e73` / 3차 `#86868b` |
| 강조 | 시스템 블루 `#0071e3` 하나(링크 `#0066cc`) |
| 서체 | Pretendard Variable (CDN dynamic subset) |
| 모서리 | 카드 28px, 내부 블록 18px, 알약 980px |
| 모션 | 등장·피드백 `cubic-bezier(.23,1,.32,1)`, 패널 열기 280ms drawer 곡선 / 닫기 200ms. ease-in 금지 |

- 구성: 반투명 고정 내비 → 히어로(「21곳의 테이블을 하나로, 636초를 158초로.」) → 지표 장 5장(한 장에 숫자 하나, 롤링) → 사례 목록(아코디언, 01 기본 펼침) → 연락(메일 복사).
- 패널: `button[aria-expanded]` + `role=region`, 높이는 `grid-template-rows 0fr↔1fr`. 키보드·해시 이동은 즉시(애니메이션 없음). 닫힌 패널은 `visibility:hidden` 으로 탭 순서에서 빠진다.
- A4 도면(svg)의 호박색은 화면에서만 CSS 속성 선택자로 블루 계열로 바꾼다. 원본 svg 는 그대로.
- 좁은 폭(≤734px): 사례 표는 행을 카드로 쌓고, 도면은 가로 스크롤.
- `prefers-reduced-motion`: 숫자 최종값 고정, 이동 없음. `prefers-contrast`·`prefers-reduced-transparency` 대응.

## 인쇄 (print)

- A4 마스터 CSS 그대로: `@page A4 15/15/17mm`, 바닥글(이름·쪽 번호), Noto Sans KR + Space Grotesk, 앰버 `#a15c00`.
- 화면 전용 영역(`#nav` `.hero` `#metrics` `#contact` 사례 목록 버튼·머리말)은 `display:none`.
- 결과 7쪽: 표지 1 + 사례 01~05 각 1쪽 + 06·07·공개 산출물 1쪽.

## 수정 흐름

1. 내용은 A4 마스터에서, 화면 레이아웃·인터랙션은 `rebuild/d/apple-emil.html` 에서 고친다.
2. `python3 rebuild/build.py` — 원본이 예상과 다르면 assert 로 멈춘다(조용히 빠뜨리지 않음).
3. 검사: 1280·390px 가로 넘침 0, 콘솔 0, 인쇄 PDF 7쪽, A4 마스터 PDF 와 쪽별 `pdftotext` 비교(전화번호 줄만 차이).
4. `out/index.html` 을 복사하고 `portfolio.pdf` 재렌더 → commit·push → www.th-oh.site 배포본 확인.

## 남은 것

- `posts/mf-vite-eager-shared.html` 은 이전 다크 체계 그대로다(이번 재구축 범위 밖).
