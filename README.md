# 제3의 눈 · THIRD EYE

> 만화 《호문쿨루스》(山本英夫)에서 영감을 받은 **웹 스토리텔링**.
> 표면 너머 — 사람의 ‘진짜 형태’를 보는 이야기.
>
> **웹인터랙션디자인 · 기말 프로젝트 / Web Interaction Design — Final Project**

순수 **HTML · CSS · JavaScript** (프레임워크/빌드 없음). 강의에서 배운
웹 스토리텔링·퍼블리싱 기법을 적용했습니다.

## 📄 두 개의 페이지

| 파일 | 설명 |
|------|------|
| **`index.html`** | 스크롤 스토리텔링 (메인). 강의 기법 시연 + 이야기 |
| **`experience.html`** | 선택형 인터랙티브 버전 (visual-novel). `index`의 ‘체험 ▶’ 버튼으로 진입 |

## ▶ 실행
- 가장 쉬움: **`index.html` 더블클릭** (인터넷 연결 시 폰트·GIF 로드)
- 권장: 로컬 서버 — `python3 -m http.server 8000` → `http://localhost:8000`

---

## 🎯 적용한 강의 기법 (index.html)

> 발표 때 “이 부분이 그 기법입니다” 라고 짚어 말할 수 있게 정리했습니다.
> HTML 안에 `<!-- 기법: … -->` 주석으로도 표시해 두었습니다.

**웹 스토리텔링 (PDF: 스토리텔링)**
- **큰 글씨 후킹** — 히어로/각 섹션 제목 (`Black Han Sans`, `clamp()`)
- **반전(명암대비)** — 어두운/밝은 섹션 교차 (`.panel--dark` ↔ `.panel--light`)
- **전체 폭 배경 + `background-attachment: fixed`** — 트레퍼네이션/지폐 섹션
- **사각형 이미지 + `figure`/`figcaption`** — 각성/소녀 섹션
- **투명이미지(cut-out PNG)** — 호문쿨루스 섹션
- **GIF** — third eye 를 사이키델릭 눈 GIF 로 (로고 + 히어로)
- **MP4 배경 영상** — 거울/자아 클라이맥스 (`autoplay muted loop`)

**웹퍼블리싱 체크리스트 (PDF: 체크리스트)**
- 시맨틱 HTML — `header`/`nav`/`main`/`section`/`figure`/`figcaption`/`footer`
- SEO/확산 — `title`, `description`, **OG(OpenGraph)**, `viewport`, **파비콘**(인라인 SVG), 웹폰트 링크
- CSS — **변수 `:root`**, `flex`/`grid`, `object-fit`, `position: sticky`(내비), `background-attachment:fixed`, `transform`/`@keyframes`, `:hover`, `mark`/`em`
- 반응형 — **`@media (max-width: 833px)`**, `.row{width:95%}`
- `scroll-behavior: smooth`, `prefers-reduced-motion` 대응

`js/site.js` 는 가볍게: `IntersectionObserver`(스크롤 등장) · sticky 내비 · 진행 바 · 배경영상 재생/일시정지.

---

## 🖼 내 이미지·영상 넣기

기본은 **빈 미디어 슬롯**(자리표시자)입니다. 파일을 `assets/` 에 넣고 아래처럼 연결하세요.
자세히는 **`assets/README.md`**.

| 자리 | 파일 (예시) | 방법 |
|------|-------------|------|
| 거리 / 각성 | `assets/street.jpg` | `index.html`의 해당 `<div class="slot">`를 `<img src="assets/street.jpg" alt="">`로 교체 |
| 소녀 | `assets/threads.jpg` | 〃 |
| 호문쿨루스(투명) | `assets/homunculus.png` | `.cutout__ph` 자리에 투명 PNG `<img>` |
| 전체폭 배경 | `assets/trepanation.jpg` | `<section ... style="--img:url('assets/trepanation.jpg')">` |
| 배경 영상 | `assets/mirror.mp4` | `<video>` 안 `<source src="assets/mirror.mp4" type="video/mp4">` 주석 해제 |
| 해설 3컷 | `assets/trepanation.jpg` 등 | `figure` 안 `<img>` |

> **이미지 최적화(강의)**: 전체폭은 최대 1400px, **500kb 이내**. `tinypng.com` 로 압축.
> 파일이름은 **한글·공백 없이**, 소문자 권장.

### third eye GIF
사이키델릭 눈 GIF 는 GIPHY 에서 URL 로 불러옵니다(인터넷 필요). 오프라인/속도용으로
로컬에 저장하려면 `assets/eye.gif` 로 받아 `index.html`·`experience.html`·`css/*` 의
GIPHY URL 을 `assets/eye.gif` 로 바꾸세요. (출처: GIPHY · trippy psychedelic eye)

---

## 🗂 구조
```
Third-Eye/
├── index.html         # 스크롤 스토리텔링 (메인)
├── experience.html    # 인터랙티브 버전 (VN)
├── css/
│   ├── site.css       # index 스타일 (강의 기법)
│   └── style.css      # experience 스타일
├── js/
│   ├── site.js        # index 인터랙션
│   ├── main.js        # experience 엔진
│   └── story.js       # experience 이야기 데이터
├── assets/            # 내 이미지·영상 (README 참고)
└── vendor/            # (선택) 오프라인 GSAP — experience 용
```

크레딧 · 영감: 山本英夫 《호문쿨루스》 · EYE GIF: GIPHY (trippy psychedelic eye). 비상업적 교육/발표용.
