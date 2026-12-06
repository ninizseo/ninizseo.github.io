# 니니즈SEO — 소개·포트폴리오 원페이지

홈페이지 SEO·GEO(AI 검색)·CRO(전환) 진단 서비스 **니니즈SEO**의 공식 소개 페이지입니다.

- 사이트: https://ninizseo.github.io/
- 크몽: https://kmong.com/@니니즈SEO
- 문의: social4841@gmail.com

## 이 페이지가 보여주는 것

- **무료 3초 진단기** — 주소 하나로 robots.txt의 AI 봇 허용 여부·제목/설명/H1/대표주소·전화/예약 동선을 즉시 확인
- 진단하는 7개 영역 (크롤링·색인 / 온페이지 / 구조화 데이터 / 성능 / AI 검색 / 전환 / 카피)
- 세 상품과 패키지 가격 (검색 진단·전환 카피·경쟁사 비교)
- 익명 처리한 사례 3건 (병원·제약 / 법무 / 제조·B2B)
- 상품별 리포트 미리보기 (표지·1쪽 이미지, 탭 전환 + 확대 모달)
- 자주 묻는 질문과 문의 경로

## 구조

```
index.html        단일 파일 (CSS·진단 스크립트 내장)
robots.txt        크롤러 정책 (AI 검색 크롤러 허용 명시)
sitemap.xml       사이트맵 (URL 1개)
llms.txt          AI 검색용 요약 (서비스·가격·사례·연락)
assets/           로고, 사례 표지 3장, 리포트 미리보기 9장(표지·1쪽·합본 webp), OG 카드, Pretendard 서브셋(woff2), 숏폼 영상·포스터
.nojekyll         GitHub Pages에서 Jekyll 처리 생략
```

## SEO·GEO 구현 메모

- `<title>`, `<meta name="description">`, Open Graph / Twitter 카드, canonical
- JSON-LD: `ProfessionalService`(서비스·가격·연락·활동 지역) + `FAQPage`(9문항)
- 시맨틱 `h1`~`h3`, `details` 기반 FAQ(스크립트 없이 동작)
- 폰트는 실제 사용 글자만 서브셋한 woff2 3종(합계 약 136KB), 이미지는 webp

## 무료 3초 진단기 (동작 방식)

- 입력: 홈페이지 주소 1칸 → `#qc-form` 제출
- 수집: 브라우저에서 직접 읽습니다. 1순위는 Jina Reader(`r.jina.ai`, `x-return-format: html`),
  실패하면 allorigins → codetabs → microlink 순으로 내려가고, 모두 막히면 수집 제한 안내와 크몽·이메일 CTA로 전환합니다.
- 검사: robots.txt의 GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended 허용 여부(경로 기준 최장 일치),
  `<title>`/`meta description` 길이, `h1` 개수, `canonical`, `noindex`, `tel:`·카톡·예약/문의 링크, HTTPS
- 결과는 30분간 localStorage에 캐시합니다. 20요청/분(Jina Reader) 한도 안에서 동작합니다.

## 배포

- 새 사이트: GitHub Pages, `ninizseo/ninizseo.github.io` 저장소 `main` 브랜치 루트 → https://ninizseo.github.io/
- 이전 주소(`cheuah/ninizseo` 저장소)에는 새 주소로 보내는 리다이렉트 안내 페이지만 남깁니다.
- 별도 빌드 과정 없음 — 파일을 그대로 올리면 됩니다. 모든 내부 자산 경로는 `assets/...` 상대 경로라 루트 도메인에서도 그대로 동작합니다.
- `google59fa53c08e4d4ad2.html`은 Google Search Console HTML 파일 인증용입니다. 새 도메인에서 같은 Google 계정으로 `https://ninizseo.github.io/` URL 접두어 속성을 추가하면 이 파일로 인증됩니다(계정이 다르면 GSC에서 새 파일을 받아 교체).
