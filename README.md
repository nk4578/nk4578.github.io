# 생활툴허브 — nk4578.github.io

무료 한국어 생활 계산기·진단·유틸리티 허브 사이트입니다. (GitHub Pages, 정적 HTML/CSS/JS)

## 페이지 구성

- `index.html` — 허브 메인 (3개 카테고리: 💰 세금·금융 계산기 / 👴 시니어·복지 진단 / 🛠️ 일상 유틸리티)
- `car-tax.html` — 2027년 자동차세 연납 할인 계산기
- `salary.html` — 2027년 연봉·월급 실수령액 계산기
- `basic-pension.html` — 기초연금 수급 모의계산기 (2026년 기준)
- `char-counter.html` — 큰글씨 글자수·메모 변환기
- `about.html`, `privacy.html` — 사이트 소개 / 개인정보처리방침
- `assets/style.css`, `assets/favicon.svg` — 공통 스타일·아이콘
- `sitemap.xml`, `robots.txt` — 검색엔진용

## 원칙

- 모든 계산은 브라우저에서만 처리하고 입력값을 서버로 전송·저장하지 않습니다.
- 각 계산기 페이지에 적용 법령·고시와 기준 시점을 표시합니다.

## 다국어 구조 (2026-12-16 확장)

| 언어 | 진입 URL | 폴더 |
|---|---|---|
| 한국어 | https://nk4578.github.io/ | `/` |
| English | https://nk4578.github.io/en/ | `/en/` |
| 日本語 | https://nk4578.github.io/ja/ | `/ja/` |

공통 툴: 복리·은퇴자산(`compound-interest.html`), 수면 주기(`sleep-calculator.html`), 큰글씨 메모(`char-counter.html` / `large-memo.html`).
영어 특화: `en/401k-ira-calculator.html`, `en/social-security-age.html`.
일본어 특화: `ja/furusato-tax.html`, `ja/pension-age.html`.
