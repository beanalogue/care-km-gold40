# CARE-KM Gold-40 · 블라인드 채점 (정적 화면)

동의대 한의과대학 S&R Lab — CARE-KM Study 2 인간 전문가 2인 블라인드 채점 화면.

- 화면: `index.html` (정적. 논문 원문·응답 데이터는 이 파일에 없다)
- 데이터: 이 화면이 Google Apps Script JSON API(`?api=1`)로 Google Sheets에 읽고 쓴다.
- 원문 40편·채점 응답은 모두 Google Sheets(`CARE-KM Gold-40 인간 블라인드 채점 DB`)에만 있다.
- AI 채점 점수·판정은 앱과 시트 어디에도 없다(블라인드 100%).

왜 정적 화면을 따로 두는가: Google Apps Script 웹앱(`script.google.com/macros/s/.../exec`)은
브라우저에 Google 계정이 2개 이상 로그인되어 있으면 `/macros/u/N/...`으로 리다이렉트되며
"Drive 404(현재 파일을 열 수 없습니다)"가 난다(Google이 다중 로그인을 지원하지 않음).
화면을 GitHub Pages에서 띄우고 데이터만 API로 주고받으면 어떤 계정·기기에서도 열린다.

이 파일은 `work/care-km-study/tools/build_static_page.py`가 `Index.html`에서 생성한다.
