`index.html`을 SamDef Modern APK를 내려받는 방문자용으로 토스(Toss) 스타일의 미니멀한 단일 화면 다운로드 페이지로 개편합니다.

## How I understood your request
| # | You asked | Result |
|---|---|---|
| 1 `[confirmed]` | "TOSS 스타일의 미니멀한 디자인" / "불필요한 텍스트는 빼고 핵심 정보만" | 어두운 골드 톤 카드와 긴 설명·푸터를 걷어내고, 여백이 넉넉한 토스 블루·화이트 중심의 단순한 단일 카드 레이아웃으로 변경. 첫 화면에는 앱 아이콘, `SamDef Modern`, 핵심 정보(버전·크기·아키텍처), 다운로드 버튼만 남김. |
| 2 `[confirmed]` | "다운로드 버튼을 크게" | 풀너비(카드 폭 100%)의 큼직한 토스 블루(`#3182F6`) 버튼(`height: 60px`, `font-size: 18px`, `border-radius: 16px`)을 화면 중심에 배치하고, 클릭·터치 시 미세한 눌림 피드백(`scale(0.98)`)을 줌. |

## You did not say, so I chose   (❓ needs your answer)
| # | When | My choice | Other choices |
|---|---|---|---|
| 3 `[confirmed]` | 방문자가 패키지명·SHA-256 체크섬을 확인하려는 경우 | 첫 화면에서는 숨기고, 버튼 아래 `상세 정보` 접힘 토글(`<details>`)을 눌렀을 때만 패키지명·SHA-256과 복사 버튼을 보여줌. | 첫 화면에 그대로 표시 / 완전히 제거 |
| 4 `[confirmed]` | `설치 방법` 3단계 안내 문구 | 제거함. | 한 줄 요약으로 남김 / `상세 정보` 토글 안에 넣음 |
| 5 `[confirmed]` | 색상 테마 | 토스 기본 스타일인 라이트 모드(`#F2F4F6` 배경, `#FFFFFF` 카드, `#3182F6` 버튼)로 고정. | 기존 다크 모드 유지 + 토스 레이아웃·블루 버튼만 적용 / 시스템 다크·라이트 자동 전환 |
| 6 `[confirmed]` | 모바일 화면에서의 버튼 위치 | PC와 동일하게 카드 안 중앙 하단에 큰 버튼 배치. | 모바일(`<=480px`)에서 화면 하단에 고정(Sticky CTA) |
| 7 `[confirmed by default]` | 웹폰트 사용 | jsDelivr CDN에서 `Pretendard` 로드, 실패 시 시스템 한글 폰트로 폴백. | 외부 요청 없이 시스템 폰트만 사용 |
| 8 `[confirmed by default]` | 앱 아이콘 | 기존 방패+체크 SVG를 유지하고 색상만 토스 블루 톤(`#E8F3FF` 배경, `#3182F6` 선)으로 변경. | 아이콘 제거 |
| 9 `[confirmed by default]` | 다운로드 버튼 문구 | `APK 다운로드 · 45.4 MB`로 파일 크기를 버튼 안에 바로 표시(별도 하단 파일명·바이트 수 줄 제거). | `APK 다운로드`만 표시하고 아래에 파일명·크기 유지 |
| 10 `[confirmed by default]` | 하단 푸터(`SamDef Modern Release Page`) | 제거함. | 유지 |

**Existing rules I follow:** 다운로드 링크(`./samdef_modern.apk`, `download="samdef_modern.apk"`) 유지 (`index.html:264`). 버전(`1.0.5-modern`)·크기(`45.4 MB`)·아키텍처(`arm64-v8a`)·패키지명(`com.samdef.modern`)·SHA-256 체크섬 값은 기존과 동일 (`index.html:255-296`, `README.md:7-12`).
**Not included:** `README.md`·`samdef_modern.apk` 수정 및 빌드 도구 도입 — 요청 범위는 `index.html` 디자인 변경뿐이며 정적 단일 파일 구조를 유지함.
3 technical choices are only in the file: `docs/superpowers/specs/2026-12-30-toss-minimal-download-page-design.md`

### Review
Skipped: standalone static `index.html` with no shared code, external consumers, or carried-over state between uses.

---

## Implementation spec
- **File to modify:** `index.html` (단일 파일 내 HTML/CSS/JS 인라인 유지, 외부 의존성은 확정된 경우 Pretendard CSS CDN만 허용).
- **Layout & components:**
  - `body`: `min-height: 100dvh`, `background: var(--bg)` (`#F2F4F6`), flexbox 중앙 정렬, 좌우 패딩 `20px`.
  - `.card`: `max-width: 420px`, `width: 100%`, `background: #FFFFFF`, `border-radius: 24px`, `padding: 36px 28px 28px`, 아주 옅은 그림자(`0 8px 30px rgba(0, 0, 0, 0.04)`). 모바일(`<=480px`)에서는 패딩을 `32px 22px 24px`로 축소.
  - `.hero`: 중앙 정렬.
    - `.app-icon`: `64px × 64px`, `border-radius: 18px`, 배경 `#E8F3FF`, 방패+체크 SVG(`#3182F6`).
    - `h1`: `SamDef Modern` (`26px`, `font-weight: 700`, `letter-spacing: -0.03em`, `#191F28`).
    - `.meta-line`: `v1.0.5-modern · arm64-v8a` (`15px`, `color: #6B7684`).
  - `.download-btn`: `<a>` (`href="./samdef_modern.apk"`, `download="samdef_modern.apk"`), `width: 100%`, `min-height: 60px`, `border-radius: 16px`, 배경 `#3182F6`, 텍스트 `#FFFFFF`, `font-size: 18px`, `font-weight: 600`.
    - hover: `#1B64DA`
    - active: `transform: scale(0.98)`
    - focus-visible: `outline: 3px solid rgba(49, 130, 246, 0.4); outline-offset: 2px`
    - 텍스트: `APK 다운로드 · 45.4 MB` (다운로드 아이콘 `20px` + 간격 `8px`).
  - `<details class="details">` (확정 시 포함):
    - `<summary>`: `상세 정보` (가운데 정렬, `14px`, `#8B95A1`, 기본 삼각형 화살표 숨기고 깔끔한 CSS chevron 표시).
    - 펼쳤을 때 항목: 패키지명(`com.samdef.modern`), 파일명(`samdef_modern.apk`), 바이트 크기(`47,568,615 bytes`), SHA-256 체크섬(`D7D50EA79767ABE3DDE56B7B158D20C61CC9C5C1B24DFC5651E2466D9AEDE289`) + `복사` 버튼.
- **Error handling (clipboard copy):** `navigator.clipboard.writeText` 실패 시(예: `file://` 또는 비-HTTPS 환경) 기존 range selection 폴백을 유지하고 버튼 문구를 `선택됨` 또는 복사 상태로 표시해 사용자가 수동 복사할 수 있게 함.
- **Verification / test plan:**
  1. HTML을 브라우저(데스크톱 `1280px` + 모바일 `375px` 뷰포트)로 열어 가로 스크롤 없음, 여백 균형, 버튼 크기(`>=56px`) 및 가독성 확인.
  2. `<a href="./samdef_modern.apk" download="samdef_modern.apk">` 링크와 속성이 그대로 유지되는지 확인.
  3. `상세 정보` 토글 열기/닫기, SHA-256 복사 버튼 클릭 시 `복사됨` 상태 전환 및 1.8초 후 복귀 확인.
  4. `README.md`의 버전·크기·아키텍처·패키지명·SHA-256 값과 불일치하는 항목이 없는지 대조.
- **Review Focus:**
  - `file://` 또는 HTTP 환경에서 `navigator.clipboard` 미지원 → 체크섬 텍스트가 선택되며 오류 없이 처리 → DevTools 콘솔 에러 없이 텍스트 선택 상태 확인.
  - 모바일 소형 화면(`360px` 폭)에서 긴 패키지명/SHA-256 문자열 → `word-break: break-all`로 카드 밖으로 넘치지 않음 → `360px` 뷰포트에서 `상세 정보` 펼친 상태로 가로 스크롤 없음 확인.
  - Pretendard CDN 로딩 실패/오프라인 → 시스템 폰트로 즉시 렌더링되며 레이아웃이 무너지지 않음 → 오프라인/차단 조건에서 폰트 폴백 확인.
  - Implementing straight from this file: add every test listed here. Before reporting the work done, the main session has one fresh reviewer check the whole diff against this file, Review Focus first, then fixes what would hurt a user. With no subagent tool, review it yourself and say so.
  - Writing a plan first: start the plan's Review Focus from this list. The user still chooses the execution method, and that method's own reviews apply instead.

## Technical choices
| # | Choice | Answer | Why |
|---|---|---|---|
| 11 | CSS 컬러 토큰 | Toss 표준 팔레트(`#F2F4F6`, `#FFFFFF`, `#191F28`, `#6B7684`, `#8B95A1`, `#3182F6`, `#1B64DA`, `#E8F3FF`) | 사용자가 요청한 토스 스타일의 시각적 일관성 확보 |
| 12 | CSS 구조 | 단일 `index.html` 인라인 `<style>` 및 `<script>` 유지 | 기존 구조 유지 (`index.html:7-337`), 정적 호스팅(GitHub Pages 등)에서 추가 요청 최소화 |
| 13 | 접근성 포커스/모션 | `:focus-visible` 링 추가, `prefers-reduced-motion: reduce` 시 버튼 scale 애니메이션 비활성화 | 키보드 탐색 및 모션 민감 사용자 지원 |
