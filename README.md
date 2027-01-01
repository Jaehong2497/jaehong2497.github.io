# 마법 요정 따라 그리기 (VS Code 프로젝트)

38개월 유아를 위한 **숫자·한글 자모·알파벳 따라 그리기 + 미니게임 6종** 단일 HTML5 웹앱입니다.
외부 라이브러리 의존성 없이 HTML5 Canvas + CSS + Vanilla JS로 작성되어, 로컬 실행 / Google Sites 코드 삽입(Embed) / Capacitor APK 빌드에 바로 사용할 수 있습니다.

## 폴더 구성
- `index.html` : 메인 단일 HTML 웹앱 (Canvas 최신본)
- `assets_base64.template.js` : `THEME_ASSETS` 이미지 경로/Base64 교체용 템플릿
- `assets/` : 실제 PNG 리소스 8종을 넣어 둘 폴더
  - `bg_sky.png` (16:9 가로 하늘 배경)
  - `fairy_main.png` (상단 인사 핑크 요정)
  - `island_num_ko.png` (숫자 한글 구슬 섬)
  - `island_num_en.png` (숫자 영어 구슬 섬)
  - `island_ko_cons.png` (한글 자음 구슬 섬)
  - `island_ko_vowel.png` (한글 모음 구슬 섬)
  - `island_en_upper.png` (알파벳 대문자 구슬 섬)
  - `island_en_lower.png` (알파벳 소문자 구슬 섬)

## VS Code 실행 방법
1. 압축을 푼 뒤 VS Code에서 폴더를 엽니다.
2. **Live Server** 확장 프로그램으로 `index.html`을 실행하거나, 브라우저로 직접 엽니다.
3. Base64 임베드 버전으로 만들 때는 `index.html` 상단의 `const THEME_ASSETS = { ... };` 블록에 Base64 값을 그대로 덮어쓰세요.

## 주요 기능 요약
- **학습 6개 카테고리**: 숫자(한글/영어), 한글(자음/모음), 알파벳(대문자/소문자)
- **순차 체크포인트 획순 판정** + 고밀도 곡선 경로(원호/베지어)
- **빨-주-노-초-파-남-보 반짝이 무지개 브러시** (고정 가이드 점선 `lineDashOffset = 0`, 호 길이 등속 시범 애니메이션)
- **랜덤 / 순서대로 옵션** (기본값 랜덤, Fisher-Yates 셔플, `localStorage` 저장)
- **자동 다음 글자 전환** (약 2.1초 후 이동, 버튼 클릭 시 취소)
- **Web Audio API BGM·효과음** + **Web Speech API TTS** (MP3 교체 훅 `APP_DATA.audioMap`)
- **미니게임 6종**: 같은그림찾기, 색칠공부, 풍선터뜨리기, 두더지 까꿍, 직쏘퍼즐, 인형옷입히기
