천자문 벽돌깨기 PWA 배포 안내

구성 파일
- index.html: 게임 본체
- manifest.webmanifest: 홈 화면 앱 설정
- sw.js: 오프라인 캐시
- icons/: 앱 아이콘

중요: 홈 화면 설치와 오프라인 실행을 위해 HTTPS로 제공되는 웹주소가 필요합니다. 이 ZIP만 휴대폰에서 열면 PWA 설치가 되지 않습니다.

배포 방법(예: GitHub Pages)
1. GitHub에 로그인하고 새 Public 저장소를 만듭니다.
2. 이 ZIP의 압축을 풀어 index.html, manifest.webmanifest, sw.js, icons 폴더를 저장소 최상위에 업로드합니다.
3. 저장소 Settings → Pages → Deploy from a branch → main / (root) → Save를 선택합니다.
4. 생성된 https://계정명.github.io/저장소명/ 주소를 삼성 인터넷으로 엽니다.
5. 게임 화면의 '홈 화면에 설치' 버튼을 누릅니다. 버튼이 보이지 않으면 삼성 인터넷 메뉴(≡) → 현재 페이지 추가 → 홈 화면을 선택합니다.

게임 진행 데이터는 브라우저의 로컬 저장소에 보관됩니다. 브라우저 데이터 삭제 또는 다른 기기에서는 진행상황이 유지되지 않을 수 있습니다.
