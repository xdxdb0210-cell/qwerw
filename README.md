# HK이노엔 랜딩페이지 리뉴얼 (Concept Redesign · v2)

[HK이노엔 공식 사이트](https://www.inno-n.com/)를 모던 프리미엄 감성으로 재해석한 **비공식 컨셉 리디자인**입니다.
순수 HTML 단일 파일 정적 페이지로, 별도 빌드 없이 바로 배포할 수 있습니다.

## v2 보완 내용

개발 지침의 원칙을 반영해 다음을 보완했습니다.

- **디자인 토큰 중앙화** — 모든 색·폰트·간격·모션·그림자를 `:root` CSS 변수로 단일 정의. 임의 색상 코드 직접 사용을 최소화(토큰 게이트).
- **접근성(a11y)** — Skip-link, ARIA 속성(`aria-modal`/`aria-expanded`/`aria-labelledby`), 키보드 포커스 가시화, ESC로 메뉴 닫기, `prefers-reduced-motion` 대응.
- **견고성** — 제품 이미지 로드 실패 시 텍스트 폴백, JS 미동작/`noscript` 환경에서도 콘텐츠가 모두 보이도록 처리.
- **SEO** — `canonical`, `theme-color`, OG 태그, `datetime` 시맨틱 마크업.

## 자체 검증

빌드 후 26개 항목 자동 검증을 통과했습니다(토큰 정의, 접근성, 구조 정합성, 임의 hex 색상 미사용 등).

## 미리보기

`index.html` 파일을 브라우저에서 열면 바로 확인할 수 있습니다.

## 주요 특징

- 단일 파일 구조, 빌드 불필요
- Pretendard + Outfit 타이포그래피, 한글 `word-break: keep-all`
- Clean Structural 디자인 + 비대칭 Bento / 에디토리얼 스플릿 / 지그재그 레이아웃
- Iconify Solar 아이콘셋, `cubic-bezier(.16,1,.3,1)` 모션
- IntersectionObserver 스크롤 등장, 플로팅 글래스 내비, 모바일 풀스크린 메뉴
- 768px 이하 단일 컬럼 자동 전환

## 섹션 구성

회사소개 · 제품(전문의약품/헬스/뷰티) · R&D · ESG · 뉴스 · 문의 CTA

## 사용 기술

| 항목 | 사용 |
|------|------|
| 마크업 | HTML5 (semantic) |
| 스타일 | Tailwind CSS (CDN) + CSS 토큰 |
| 폰트 | Pretendard, Outfit |
| 아이콘 | Iconify (Solar) |
| 모션 | CSS keyframes + IntersectionObserver |


## 이미지 (img/ 폴더)

제품 이미지는 `img/` 폴더의 SVG 플레이스홀더로 연결되어 있습니다 (상대경로).

| 파일 | 사용 위치 |
|------|-----------|
| `img/kcab.png` | 케이캡 (Medicine) |
| `img/condition.png` | 컨디션 (Health) |
| `img/bewants.png` | 비원츠 (Beauty) |

제품 이미지는 모두 `img/` 폴더에 로컬로 포함되어 있으며 상대경로로 연결됩니다.
다른 사진으로 바꾸려면 같은 파일명으로 덮어쓰거나 `index.html`의 `src` 경로를 수정하면 됩니다.
이미지 로드 실패 시 텍스트 폴백이 자동으로 표시됩니다.


## 오프라인/자립형 (외부 의존성 제거)

모든 외부 리소스를 로컬로 내장하여 **인터넷 연결 없이도 완전히 동작**합니다.

- Tailwind CSS → 사용 클래스만 추출해 `index.html`에 인라인
- Pretendard·Outfit 폰트 → `fonts/` 폴더에 self-host (`@font-face` 상대경로)
- 아이콘 → 모두 인라인 SVG로 치환 (CDN 호출 없음)
- 제품·OG 이미지 → `img/` 폴더 로컬 파일

남아있는 외부 주소는 실제 이동용 링크(문의/이노엔몰/SNS)와 SEO 메타(canonical/og:url)뿐이며,
페이지 렌더링에는 어떤 외부 요청도 발생하지 않습니다(네트워크 차단 환경에서 검증 완료).

## 배포 (GitHub Pages)

1. 이 저장소를 GitHub에 푸시합니다.
2. **Settings → Pages → Branch: `main` / root** 선택 후 저장합니다.
3. 잠시 후 `https://<username>.github.io/<repo>/` 에서 확인할 수 있습니다.

## 면책 (Disclaimer)

본 프로젝트는 디자인 학습 및 포트폴리오 목적의 **비공식 컨셉 리디자인**입니다.
HK이노엔 및 관련 상표·제품 이미지의 권리는 에이치케이이노엔(주)에 있으며,
상업적 용도로 사용되지 않습니다.
