하루 한 걸음 V3.1 | 설치형 웹앱(PWA)
========================================
Android/iPad 공용 대안. APK/IPA가 아니며 HTTPS 호스팅 필요.
index.html, manifest.webmanifest, sw.js, icon-*.png를 같은 웹 폴더에 업로드하세요.

예시: GitHub Pages (무료 공개 저장소)
1. https://github.com 에서 계정 로그인 후 새 공개 저장소 생성(예: one-step-learning).
2. 압축을 풀고 이 폴더의 index.html, manifest.webmanifest, sw.js, icon-*.png, .nojekyll을 저장소 루트에 업로드하고 Commit changes. README는 선택 사항입니다.
3. 저장소 Settings > Pages > Source: Deploy from a branch > Branch main, /(root) > Save.
4. Pages 화면에 표시되는 HTTPS 주소를 두 태블릿에서 엽니다.
5. Galaxy Tab Chrome: 메뉴(점 3개) > 홈 화면에 추가/앱 설치.
   iPad Safari: 공유 > 홈 화면에 추가 > 추가.
6. 홈 화면의 하루 한 걸음 아이콘 실행. 기기를 가로로 돌려 사용.

주의: GitHub Pages 사이트는 공개됩니다. 학습 기록/백업 JSON 또는 개인 정보는 저장소에 올리지 마세요. 프로그램 자체만 게시합니다. 학습 기록은 각각의 브라우저/웹앱 저장소에 남으며 호스팅 서버로 학습 데이터를 전송하는 코드는 없습니다. 음성 인식은 브라우저 제공 서비스에 전송될 수 있고 보호자 동의가 필요합니다.

첫 접속과 음성 인식에 인터넷이 필요할 수 있습니다. 서비스 워커는 오프라인 학습 화면 캐시를 위해 포함되어 있으나 이 환경에서는 실제 HTTPS 배포 및 오프라인 설치 테스트를 수행하지 못했습니다. iPadOS 17 Safari 홈 화면 웹앱의 마이크 음성 인식 지원은 기기에서 직접 확인하세요. 미지원 시 부모님 확인 기능 이용. 네이티브 앱과는 별도 저장소이며 자동 동기화 없음. 이전 기록은 부모님 설정에서 JSON 내보내기/가져오기로 이전(학습 시작 전, 같은 날짜 덮어쓰지 않음). 비밀번호는 포함하지 않습니다. 최초 PIN 1234 변경 권장.
