# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

HTML, CSS, JavaScript, Tailwind CSS로 제작하는 반응형 개발자 웹 이력서(포트폴리오) 정적 사이트. 상세 개발 단계와 콘텐츠 구성은 `ROADMAP.md`를 참고할 것.

현재 저장소는 초기 단계이며 코드는 아직 작성되지 않았음 (`ROADMAP.md`만 존재). 신규 파일 작성 시 `ROADMAP.md`의 Phase별 폴더 구조를 따를 것:

```
/
├── index.html
├── /css
│   └── style.css        # Tailwind 커스텀 스타일(필요 시)
├── /js
│   └── main.js           # 인터랙션(다크모드, 스무스 스크롤 등)
├── /assets
│   ├── /images
│   └── /icons
```

## 기술 스택

- HTML5 (시맨틱 태그: `header`, `nav`, `main`, `section`, `footer`)
- Tailwind CSS — CDN 방식(`<script src="https://cdn.tailwindcss.com">`) 또는 `tailwindcss` CLI 빌드 중 선택
- Vanilla JavaScript (프레임워크 미사용)
- 순수 정적 사이트 — 별도 백엔드/빌드 서버 없음

## 개발 명령어

Tailwind를 CDN이 아닌 CLI 빌드 방식으로 설정한 경우에만 해당:

```bash
npm install -D tailwindcss   # 최초 1회
npx tailwindcss init          # 최초 1회, tailwind.config.js 생성
npx tailwindcss -o ./css/output.css --watch   # 개발 중 실시간 빌드
npx tailwindcss -o ./css/output.css --minify  # 배포용 빌드
```

빌드/테스트 자동화 도구(번들러, 린터, 테스트 러너)는 아직 설정되어 있지 않음. 로컬 확인은 `index.html`을 브라우저에서 직접 열거나 Live Server 등의 정적 서버로 확인.

## 언어 및 커뮤니케이션 규칙

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

## 아키텍처 메모

- 단일 페이지(`index.html`) 내 섹션 앵커(`#about`, `#skills`, `#projects`, `#contact`)로 구성되는 원페이지 이력서 구조 (`ROADMAP.md` Phase 3 참고)
- 다크모드는 `dark:` variant + `localStorage` 상태 저장 방식 사용 (`ROADMAP.md` Phase 5 참고)
- 배포 대상은 GitHub Pages / Netlify / Vercel 등 정적 호스팅이며, CI/CD 파이프라인은 아직 없음
