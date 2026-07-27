# 개발자 웹 이력서 프로젝트 로드맵

## 프로젝트 개요
- **목표**: HTML, CSS, JavaScript, TailwindCSS로 제작하는 반응형 개발자 웹 이력서(포트폴리오) 사이트
- **기술 스택**: HTML5, CSS3, Vanilla JavaScript, Tailwind CSS (CDN 또는 CLI 빌드)
- **배포 대상**: 정적 사이트 호스팅 (GitHub Pages / Netlify / Vercel 중 선택)

---

## Phase 1. 프로젝트 준비
- [ ] 프로젝트 폴더 구조 설계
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
  └── ROADMAP.md
  ```
- [ ] Tailwind CSS 설정
  - 빠른 시작: CDN 방식 (`<script src="https://cdn.tailwindcss.com">`)
  - 정식 빌드: `npm init -y` → `npm install -D tailwindcss` → `npx tailwindcss init`
- [ ] Git 저장소 초기화 및 `.gitignore` 작성 (node_modules 등)

---

## Phase 2. 콘텐츠 구성 (일반적인 이력서 항목)
- [ ] **헤더(Header)**: 이름, 직무(예: Frontend Developer), 한줄 소개, 프로필 사진
- [ ] **연락처(Contact)**: 이메일, GitHub, LinkedIn, 블로그 링크
- [ ] **자기소개(About Me)**: 3~4줄 요약 소개
- [ ] **기술 스택(Skills)**: 사용 가능한 언어/프레임워크/툴 뱃지 형태로 나열
- [ ] **경력/프로젝트(Experience & Projects)**: 프로젝트명, 기간, 설명, 사용 기술, 링크(Github/Demo)
- [ ] **학력(Education)**: 학교명, 전공, 재학 기간
- [ ] **자격증/수상(Certificates & Awards)** (선택)
- [ ] **푸터(Footer)**: 저작권, SNS 아이콘 링크

---

## Phase 3. 레이아웃 & 마크업 (HTML)
- [ ] 시맨틱 태그로 기본 골격 작성 (`header`, `nav`, `main`, `section`, `footer`)
- [ ] 섹션별 앵커(id) 지정 (`#about`, `#skills`, `#projects`, `#contact`)
- [ ] 네비게이션 바 + 스무스 스크롤 앵커 링크 구성
- [ ] 접근성 고려: `alt` 속성, `aria-label`, 시맨틱 구조 준수

---

## Phase 4. 스타일링 (Tailwind CSS)
- [ ] 컬러 테마 및 폰트 설정 (tailwind.config.js에서 커스터마이징)
- [ ] 반응형 그리드/플렉스 레이아웃 (`sm:`, `md:`, `lg:` 브레이크포인트)
- [ ] 컴포넌트 스타일링
  - [ ] 히어로 섹션
  - [ ] 기술 스택 뱃지/카드
  - [ ] 프로젝트 카드 (hover 효과)
  - [ ] 버튼 및 링크 스타일
- [ ] 다크 모드 지원 (`dark:` variant)
- [ ] 모바일 우선(Mobile-first) 반응형 점검

---

## Phase 5. 인터랙션 (JavaScript)
- [ ] 다크모드 토글 버튼 (localStorage로 상태 저장)
- [ ] 모바일 햄버거 메뉴 토글
- [ ] 스크롤 시 네비게이션 강조(active section highlight)
- [ ] 스크롤 애니메이션(fade-in/slide-in) - Intersection Observer 활용
- [ ] (선택) 연락처 폼 유효성 검사 또는 mailto 연동

---

## Phase 6. 최적화 및 품질 점검
- [ ] 이미지 최적화(WebP, lazy loading)
- [ ] Lighthouse 성능/접근성/SEO 점수 확인
- [ ] 메타 태그 및 Open Graph 태그 추가 (SEO, SNS 공유 미리보기)
- [ ] 크로스 브라우저 테스트 (Chrome, Edge, Firefox, Safari)
- [ ] 반응형 테스트 (모바일 / 태블릿 / 데스크탑)
- [ ] HTML/CSS 유효성 검사

---

## Phase 7. 배포
- [ ] favicon 추가
- [ ] Tailwind CDN 사용 시 → 그대로 정적 배포 / CLI 빌드 시 → `npx tailwindcss -o ./css/output.css --minify`
- [ ] GitHub Pages 또는 Netlify/Vercel에 배포
- [ ] 커스텀 도메인 연결 (선택)

---

## Phase 8. 향후 개선 아이디어 (Optional)
- [ ] 다국어 지원 (한/영 전환)
- [ ] PDF 이력서 다운로드 버튼
- [ ] 방문자 카운터 또는 애널리틱스 연동
- [ ] 블로그 섹션 또는 외부 블로그 RSS 연동
