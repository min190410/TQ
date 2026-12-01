# 교원자격증 심사

사범대학 교원자격증 취득 요건(전공·교직 과목, 성적, 인적성검사, CPR, 성인지교육, 무시험검정원서)을 판정하는 담당자용 사이트입니다.

- 학생 데이터는 이 저장소에 올리지 않습니다. 사이트 화면에서 올린 엑셀은 로그인한 구글 계정의 드라이브에만 저장됩니다.
- `index.html`의 `CONFIG`에 OAuth 클라이언트 ID와 허용할 구글 계정 이메일을 넣어야 로그인할 수 있습니다.

## 설정 순서
1. 이 저장소를 GitHub Pages로 공개합니다 (Settings → Pages → Branch: main, / (root)).
2. Google Cloud Console에서 프로젝트를 만들고 Google Drive API를 사용 설정합니다.
3. OAuth 동의 화면을 설정합니다 (학교 계정: 내부 / 개인 계정: 외부 + 테스트 사용자 추가).
4. OAuth 클라이언트 ID(웹 애플리케이션)를 만들고, 승인된 JavaScript 원본에 `https://아이디.github.io`를 넣습니다.
5. `index.html`의 `CONFIG`에 클라이언트 ID와 허용 이메일을 넣고 커밋합니다.
