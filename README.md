# Hi, I'm nerueldev 👋

**AI 애플리케이션 · 웹 서비스 · 인터랙티브 게임**을 기획부터 구현, 자동화 테스트, 배포까지 직접 만드는 개발자입니다.
아이디어가 코드에 머물지 않고 **누구나 브라우저에서 바로 써볼 수 있는 완성도**까지 마무리하는 것을 지향합니다.

모든 프로젝트는 설치나 API 키 없이 브라우저에서 바로 체험할 수 있습니다.

---

## AI · Web

### [Project Espera 2.0](https://github.com/nerueldev/project-espera-portfolio) — 여러 AI에게 일을 나눠 맡기는 개인용 워크스페이스
> *지휘자 AI가 다른 AI에게 대화·작업을 위임하고, 사용자가 허용하거나 거부한 결과를 한 대화에서 확인합니다.*

- **핵심 구현**: `delegate` 태그 기반 대화·작업 위임, 사용자 승인 흐름, 연결이 끊겨도 같은 작업을 다시 만들지 않는 복구 설계, Durable Object 턴 조율·SSE, Workers AI + Vectorize 장기 기억
- **Stack**: `React` · `TypeScript` · `Cloudflare Workers (Hono) / D1 / Durable Objects / Vectorize` · `AWS EC2` · `Vitest` · `Playwright`
- **Links**: [브라우저 데모](https://nerueldev.github.io/project-espera-portfolio/) · [50초 시연 영상](https://github.com/nerueldev/project-espera-portfolio/releases/download/v2.0.0-beta.2/Project-Espera.mp4) · [Repository](https://github.com/nerueldev/project-espera-portfolio)

### [Housing FAQ Assistant (HFA) v7](https://github.com/nerueldev/hfa-portfolio) — 근거를 보여 주는 주택관리 문서 RAG 챗봇
> *인턴십에서 만든 사내 도우미를 실제 데이터 없이 다시 정리한 공개판입니다.*

- **핵심 구현**: PDF·DOCX·**HWPX**·XLSX·PPTX 직접 파싱, Parent-Child 청킹 + 하이브리드 검색, 답변마다 후보별 점수와 탈락 사유를 펼쳐 보는 근거 추적 패널, `[n]` 본문 인용, SSE 스트리밍, 오프라인 RAG 평가(Hit@k·MRR·무근거 거절률)
- **Stack**: `Next.js 15` · `TypeScript` · `Supabase pgvector` · 로컬 e5 임베딩 · `Groq` · `GitHub Actions`
- **Links**: [인터랙티브 데모](https://nerueldev.github.io/hfa-portfolio/) · [Repository](https://github.com/nerueldev/hfa-portfolio)

### [ACT · AI Career Tutor 3.0](https://github.com/nerueldev/act-portfolio) — 대학생 AI 커리어 상담
> *인천대 사회과학대학 「Social Science Meets AI」 출품작 · 4인 팀에서 개발 전담*

- **핵심 구현**: 경험 입력 → 요약 확인 → 주간 실행 과제로 이어지는 상담 흐름, 웹 검색 분기와 마감 지난 공고·인용 없는 답 서버 측 필터, 단위·통합 테스트 102개와 54문항 평가 드라이런, CI
- **Stack**: `Node.js` · `Express` · 빌드 없는 ES 모듈 · `node --test` · `Playwright`
- **Links**: [오프라인 데모](https://act-2-two.vercel.app) · [Repository](https://github.com/nerueldev/act-portfolio)

---

## Games · Interactive

### [인천 갯벌 탐험 2.1](https://github.com/nerueldev/incheon-getbeol-unity) — Unity 2.5D 생태 탐험 웹게임
> *2026 인천과학상점 공모전 출품작 · "인천의 자연에서 과학을 발견하다."*

- **핵심 구현**: 레이어형 2.5D 장면, 데스크톱·모바일 **가로/세로 네이티브 전환(플레이 상태·타이머 유지)**, 20종 포즈 마스코트, 실제 WebGL 빌드 기반 자동 QA
- **Stack**: `Unity 6` · `C#` · `WebGL` · `Python QA`
- **Links**: [Play Now](https://nerueldev.github.io/incheon-getbeol-unity/) · [홍보 영상](https://youtu.be/F3VBV0OvAGc) · [Repository](https://github.com/nerueldev/incheon-getbeol-unity)

### [C/C++ Yeze](https://github.com/nerueldev/ccpp-yeze) — C/C++ 시험 대비 비주얼 노벨
> *Godot 4 프로토타입 → 빌드 없는 HTML/CSS/JS 웹앱*

- **핵심 구현**: 4개 루트·25단원, 코드 줄별 추적 시뮬레이터, 퀴즈 81개·예제 51개를 **실제 C/C++ 컴파일러로 실행해 정답 검증**, Python 콘텐츠 빌드 파이프라인
- **Stack**: `JavaScript` · `Python` · `Godot 4` · `Playwright`
- **Links**: [Play Now](https://nerueldev.github.io/ccpp-yeze/) · [Repository](https://github.com/nerueldev/ccpp-yeze)

### [Project Midnight](https://github.com/nerueldev/project-midnight) — 비 그친 새벽 도시를 걷는 1인칭 산책
- **핵심 구현**: GLSL 젖은 노면·반사 셰이더, 코드로 그린 텍스처와 `InstancedMesh`, Web Audio로 합성한 빗소리와 음악, 단일 HTML 파일 배포
- **Stack**: `Three.js` · `GLSL` · `Web Audio`
- **Links**: [Play Now](https://nerueldev.github.io/project-midnight/) · [Repository](https://github.com/nerueldev/project-midnight)

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | `TypeScript` `JavaScript` `Python` `C#` `C/C++` `SQL` |
| **Web & AI** | `React` `Next.js` `Node.js` `Hono` `Express` `RAG (pgvector)` `LLM Eval` `Multi-Agent Workflows` |
| **Game & Graphics** | `Unity (WebGL)` `Three.js` `GLSL` `Godot 4` |
| **Infra & QA** | `Cloudflare Workers / Pages / D1` `Vercel` `Supabase` `GitHub Actions` `Playwright` `Vitest` |

---

## Contact

- GitHub: [@nerueldev](https://github.com/nerueldev)
