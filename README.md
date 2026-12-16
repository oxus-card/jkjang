# 옥서스 장종국 디지털 명함

장종국 차장 · JANG JONG KUK · Sales Manager · 영업본부 / 국내영업팀

공개 주소: https://oxus-card.github.io/jkjang/

## 기능
- 전화, 이메일 복사 및 메일 앱 선택, 홈페이지, 지도 앱 선택 및 주소 복사
- vCard 연락처 저장
- 카카오톡 카드형 공유, URL 복사, 지원 기기의 시스템 공유
- 모바일 반응형 레이아웃

## GitHub Pages
Settings → Pages → Build and deployment → Deploy from a branch → main / (root)
별도 빌드 없이 정적 파일을 배포합니다.

## 파일 구조
- index.html: 화면 구조 및 공유 메타 정보
- styles.css: 반응형 디자인
- app.js: 메일·지도·저장·공유 동작
- config.js: 공개 웹용 카카오 JavaScript SDK 키 (관리자/REST API 키 금지)
- assets/building.webp, logo-white.webp: 제공받은 배경 및 로고
- assets/share.png: 카드형 공유 이미지 (800 × 400)
- assets/jang-jong-kuk.vcf: 저장할 연락처

카카오 개발자 콘솔에 https://oxus-card.github.io 가 등록되어 있어야 합니다.
휴대폰에서 실제 통화, 지도 앱, 카카오톡 및 연락처 가져오기는 별도 확인하세요.
