# 비아테 무료 계산기 & 도구 (viate-tools)

세금·절세 계산기와 생활에 바로 쓰는 무료 도구를 모아 두는 GitHub Pages 저장소입니다.
설치 없이 브라우저에서 바로 동작하는 정적 HTML/CSS/JavaScript 페이지로만 구성됩니다.

**사이트 주소:** https://viate90-ux.github.io/viate-tools/

## 도구 목록

| 도구 | 주소 | 설명 |
| --- | --- | --- |
| 2026 해외주식 양도소득세 손익통산 계산기 | [`overseas-stock-tax-2026.html`](https://viate90-ux.github.io/viate-tools/overseas-stock-tax-2026.html) | 종목별 실현 손익 통산, 기본공제 250만 원, 양도소득세 20%·지방소득세 2%, 추가 손실 확정 시 절세액 계산 |

## 구성

- `index.html` — 도구 모음 허브
- `overseas-stock-tax-2026.html` — 해외주식 양도소득세 계산기 (단일 파일, 외부 의존성 없음)
- `sitemap.xml`, `robots.txt` — 검색엔진 색인용
- `CNAME` 없음 — GitHub Pages 기본 주소(`<owner>.github.io/viate-tools/`) 사용

## 비아테 채널

- 티스토리: https://viate.tistory.com
- Blogger: https://viate-notes.blogspot.com

## 참고

- 계산 결과는 참고용이며, 실제 세금 신고는 증권사 자료와 세무서 기준에 따릅니다.
- 입력값은 서버로 보내지 않고 사용자의 브라우저(localStorage)에만 저장됩니다.
