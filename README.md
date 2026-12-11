# 안녕하세요, 박태준입니다 👋

커머스와 B2B 콘솔을 만들어 온 **6년 차 프론트엔드 개발자**입니다.
화면 구조를 처음부터 설계하고 끝까지 책임지는 일, 운영하는 사람이 덜 번거롭도록
AI와 자동화로 일하는 방식을 바꾸는 일에 관심이 많습니다.

- 📁 Portfolio: [노션에서 보기](https://rebel-planarian-2a8.notion.site/Portfolio-1f7eb0661bf7802985a9f3f272f595e4)

## Tech Stack
- **Frontend** · TypeScript, React, Next.js 14 (App Router, 서버 액션, SSR), TanStack Query, Zustand, MobX
- **UI** · Tailwind CSS, shadcn/ui, SCSS, ApexCharts, Tiptap
- **API/Auth** · OpenAPI Generator, jose(JWT), httpOnly 쿠키 세션
- **Infra/DevOps** · AWS (EC2, RDS, Lambda@Edge, CloudFront, S3), nginx, Docker, GitLab CI, Jenkins
- **Test** · Vitest, Playwright, Jest, React Testing Library, MSW
- **AI** · Claude Code, Cursor, Figma MCP, Slack AI 에이전트

## 💼 Work

**팀스파르타 · 기업용 GPU 클라우드 콘솔** (2025.06 ~ 2025.12)
#### 🖥️ 사용자·관리자 콘솔 2종 신규 구축 — 프론트엔드 PL (4인 팀)
보안 인증(CSAP)이 필요한 GPU 클라우드 콘솔 약 50페이지를 7개월 만에 출시 (Next.js 14, TypeScript)
- **상태 설계**: 서버 데이터는 TanStack Query, 화면 상태는 Zustand로 나누고, 데이터 성격에 따라 갱신 주기와 캐시 무효화를 다르게 설계
- **인증·세션**: 토큰을 httpOnly 쿠키에 두고 서버에서만 API를 호출하는 구조, 서버와 주기적으로 맞추는 세션 타이머와 연장 흐름 구현
- **API 계약**: OpenAPI 스펙 3개로 타입과 클라이언트를 자동 생성해 백엔드 변경을 타입 에러로 바로 확인
- **공통 컴포넌트**: 공용 컴포넌트 50여 종, 차트 20여 종을 설계하고 기준을 README로 공유
- **협업**: 외부 기획사, 고객사 백엔드와 일정표와 이슈 시트로 요구사항 변경을 관리하며 일정 안에 출시

**주식회사 깃컴퍼니 · 라이프스타일 브랜드 커머스** (2022.04 ~ 2026.10)
#### 🛒 콜린스 자사몰 — 프론트엔드 1인 담당 (월평균 주문 약 3,000건)
- **구조 전환**: Spring Boot 템플릿에 묶여 있던 화면을 React로 분리한 뒤 Next.js(SSR)로 단계적으로 전환
- **구매 흐름**: 회원가입과 카카오 로그인부터 결제, 주문 완료까지 전체 구현
- **성능**: 이미지 지연 로딩과 리뉴얼로 LCP 2초에서 0.5초로 개선
- **공유 미리보기**: CloudFront Lambda@Edge에서 크롤러 요청만 골라 제품별 OG 태그를 응답

#### 🛠️ 내부 어드민 — 기획·개발·배포 1인
- 제품 상세와 홈 화면 CMS, 브랜드 아카이브, 재입고 알림 기획과 구현
- 운영팀의 '주문 복사' 요청을 다시 들여다보고 주문 템플릿으로 바꿔 설계, 건당 처리 시간 15분에서 3분으로 단축

#### 🤖 운영 자동화와 Cafe24 이관 (2026)
- **AI 운영 셀프서비스**: Slack 요청으로 AI 에이전트가 콘텐츠를 수정하고 배포하도록 구성, 반영 시간 약 1시간에서 1분으로 단축
- **안전장치**: AI가 고칠 수 있는 범위를 모듈 파일 단위로 제한하고, 실서버 배포는 사람이 승인해야만 진행
- **디자인 검수 도구**: Figma API 값과 실제 화면의 CSS를 요소 단위로 비교
- **이관과 운영**: Cafe24 이관 프론트엔드 단독 구현, 서버 침해 사고 무중단 복구와 AWS 정리

**주식회사 보이스루 · 번역 플랫폼 밍글로** (2020.08 ~ 2021.10)
#### 🌐 번역가·운영자 업무 도구 — 프론트엔드 겸 TPM
- 번역 작업 대시보드, 번역가 정산 시스템, 번역가 내부 채팅 기획과 구현
- 번역 에디터의 속도와 사용성 개선

## 📌 Side Projects

| 프로젝트 | 설명 | 스택 |
|---|---|---|
| [figma-css-diff](https://github.com/TaeJuneP/figma-css-diff) | Figma 시안 값과 실제 페이지의 CSS를 요소 단위로 비교해 어긋난 값을 숫자로 알려 주는 디자인 검수 도구 | TypeScript, Playwright, Vitest |
| [fe-security-lab](https://github.com/TaeJuneP/fe-security-lab) | 보안 헤더와 쿠키 설정을 자동으로 점검하는 CLI, CI에서 배포 전 차단 가능 | TypeScript, Node.js, Vitest |
