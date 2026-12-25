# 서번트(Savant) 명제 생성기 — 화면 한 장짜리 웹 페이지 — Claude 작업 메모

- 규약은 포켓 그리모어+(`CastleQ/pocket-grimoire`) `CLAUDE.md`와 같다: 한국어·쉬운 말, **main에 합치기(배포)는 매번 CastleQ 허가 후** — 이전 요청의 "배포해"는 다음 작업에 이어지지 않는다.
- 이 저장소는 **공개**다. 운영 정보·사고 경위는 여기에 쓰지 않는다.
- 작업 세션 기록은 비공개 저장소 `CastleQ/BOTC-project-note`의 `sessions/`에 남긴다.
- 사고·복구가 필요하면 같은 저장소의 `복구안내.md`부터 본다(BOTC 저장소 전체 공용). 새 사고는 세션 기록 + 그 표에 한 줄.

## 앞으로의 계획 — 포켓 그리모어+에 합치기
- 이 웹앱의 기능은 나중에 포켓 그리모어+(PG+)에 합칠 예정이다(시점 미정). 합치면 없어질 부분은 지금 고치지 않는다.
- 일부러 남겨 둔 것(2026-12-25 점검):
  - `index.html`의 서번트 아이콘을 `https://botc.app/assets/savant_g-n6x1YgAZ.webp`에서 직접 불러온다. botc.app이 파일 이름을 바꾸면 깨지지만, 합칠 때 PG+에 있는 아이콘을 쓰기로 했다.
  - Firefox에서 새로고침하면 언어 선택 상자는 "English"인데 한글 명제가 나올 수 있다(`script.js`의 `STATE.language`가 항상 `'kr'`로 시작). 이번에는 고치지 않았다.

## 작업 요령
- 만들기·테스트 도구 없음: 정적 파일(`index.html`·`script.js`·`data.js`·`style.css`)뿐. `main`에 올리면 GitHub Pages로 약 1분 뒤 `https://castleq.github.io/BOTC-Savant-generator/`에 반영된다.
- 명제 겹침 확인: Playwright(`NODE_PATH=$(npm root -g) node 스크립트`)로 `index.html`을 열고, 너비 360·412·430·540px에서 `SAVANT_DATA_KR`·`SAVANT_DATA_EN` 전부를 `#proposition-text`에 넣어 `#generate-btn` 위쪽을 넘는지 잰다. 넘침은 401~600px에서만 났다.
- 명제를 추가·수정하면 중복부터 확인한다: 같은 명제가 두 번 있으면 두 배로 자주 나온다.
