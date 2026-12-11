# 교원자격증 심사

사범대학 교원자격증 취득 요건(전공·교직 과목, 성적, 인적성검사, CPR, 성인지교육, 무시험검정원서)을 판정하는 담당자용 사이트입니다.

- 학생 데이터는 이 저장소에 올리지 않습니다. 사이트 화면에서 올린 엑셀은 로그인한 구글 계정의 드라이브에만 저장됩니다.
- `index.html`의 `CONFIG`에 OAuth 클라이언트 ID와 허용할 구글 계정의 지문 값(메일 주소의 SHA-256)을 넣어야 로그인할 수 있습니다. 메일 주소 자체는 코드에 넣지 않습니다.

## 설정 순서
1. 이 저장소를 GitHub Pages로 공개합니다 (Settings → Pages → Branch: main, / (root)).
2. Google Cloud Console에서 프로젝트를 만들고 Google Drive API를 사용 설정합니다.
3. Google 인증 플랫폼에서 앱을 등록합니다. 대상은 '외부', 게시 상태는 '테스트'로 두고 테스트 사용자에 전용 계정 하나만 추가합니다 (다른 계정은 구글 로그인 단계에서 차단됨).
4. OAuth 클라이언트 ID(웹 애플리케이션)를 만들고, 승인된 JavaScript 원본에 `https://min190410.github.io`를 넣습니다 (경로 없이). 리디렉션 URI는 비워 둡니다.
5. 미비 학생 확인 메일(Gmail 임시보관함 초안)을 쓰려면 같은 프로젝트에서 Gmail API를 사용 설정하고, Google 인증 플랫폼 → 데이터 액세스에 `https://www.googleapis.com/auth/gmail.compose` 범위를 추가합니다. 사이트는 초안을 만들기만 하고 메일을 보내지 않습니다.
6. `index.html`의 `CONFIG`에 클라이언트 ID(`CLIENT_ID`)와 허용 계정 지문 값(`ALLOWED_EMAIL_HASH`)을 넣고 커밋합니다. 클라이언트 보안 비밀은 넣지 않습니다.

사이트 주소: https://min190410.github.io/TQ/
