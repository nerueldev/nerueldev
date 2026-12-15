# Hi, I'm nerueldev 👋

**AI 애플리케이션 · 웹 서비스 · 인터랙티브 게임**을 기획부터 구현, 자동화 테스트, 라이브 배포까지 직접 만드는 개발자입니다.  
아이디어가 코드에 머물지 않고 **누구나 브라우저에서 바로 써볼 수 있는 완성도**까지 마무리하는 것을 지향합니다.

---

## Featured Projects (Public)

### 1. [Project Espera](https://github.com/nerueldev/project-espera) — Provider-Independent Personal AI Workspace
> *"모델은 바꿔도, 맥락은 그대로."*

특정 AI 회사나 모델에 종속되지 않고 대화 기록, 페르소나, **사용자 승인형 장기 Memory**, 프로젝트 맥락을 유지하는 개인용 AI 워크스페이스입니다.

- **핵심 구현**: BYOK 멀티 프로바이더(OpenAI·Anthropic·Gemini·OpenAI-compatible), 승인 기반 Memory 라이프사이클(`Pending → Active`), AES-GCM 키 암호화, GitHub OAuth 멀티유저 격리, Playwright E2E·Vitest·CodeQL CI
- **Stack**: `React 19` · `TypeScript` · `Tailwind CSS` · `Cloudflare Workers (Hono)` · `Cloudflare D1`
- **Links**: [Live Demo](https://project-espera-web.pages.dev) · [Repository](https://github.com/nerueldev/project-espera)

---

### 2. [인천 갯벌 탐험 2.1](https://github.com/nerueldev/incheon-getbeol-unity) — Unity 2.5D 생태 탐험 웹게임
> *2026 인천과학상점 공모전 출품작 · "인천의 자연에서 과학을 발견하다."*

송도·강화 남단·영종·장봉 갯벌의 생물 18종을 관찰 단서로 찾아 도감을 채우는 인터랙티브 생태 탐험 웹게임입니다. HTML 프로토타입(1.0)에서 출발해 Unity(2.1)로 전면 고도화했습니다.

- **핵심 구현**: 레이어형 2.5D 장면 및 커스텀 셰이더, 데스크톱·모바일 **가로/세로 네이티브 전환(플레이 상태·타이머 유지)**, 20종 포즈 마스코트, 실제 WebGL 빌드 기반 자동화 QA(`web_qa.py`)
- **Stack**: `Unity` · `C#` · `ShaderLab / HLSL` · `WebGL` · `Python QA`
- **Links**: [Play Now](https://nerueldev.github.io/incheon-getbeol-unity/) · [Promo Video](https://youtu.be/F3VBV0OvAGc) · [Repository](https://github.com/nerueldev/incheon-getbeol-unity)

---

### 3. [C/C++ Yeze](https://github.com/nerueldev/ccpp-yeze) — C/C++ 학습용 비주얼 노벨 웹게임
> *Godot 4.7 프로토타입 → 반응형 HTML/CSS/JS 웹앱 포팅*

C언어·C++ 중간/기말고사 4개 루트(25단원)를 스토리·코드 추적 시뮬레이터·보스전(56제)·오답노트로 학습하는 교육용 웹게임입니다.

- **핵심 구현**: Python 저작 파이프라인에서 출력 예측 문제를 실제 **`gcc`/`g++`로 컴파일·실행해 정답 자동 검증**, 한국어 받침에 따른 조사 자동 치환, 코드 줄별 추적기, IndexedDB 세이브/로드
- **Stack**: `Godot 4` · `GDScript` · `HTML / CSS / JavaScript` · `Python` · `IndexedDB`
- **Links**: [Play Now](https://nerueldev.github.io/ccpp-yeze/) · [Repository](https://github.com/nerueldev/ccpp-yeze)

---

## Upcoming Public Projects *(고도화 후 공개 예정)*

- **Housing FAQ Assistant (HFA)** — 인턴십 실무 기반 주택관리 문서 RAG 챗봇 (`Next.js 15` · `TypeScript` · `Supabase pgvector` · 로컬 임베딩 · `HWPX`/PDF/DOCX 파싱 · Gemini Vision OCR)
- **ACT · AI Career Tutor** — AI 커리어 상담 및 최신 활동 정보 추천 플랫폼 (`Express` · `LLM Eval` 기반 구체 항목 비율 **59% → 88%**, 마감 공고 추천 **1건 → 0건** 개선 · 4인 팀 공동 기획 / 개발 주도)

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | `TypeScript` `JavaScript` `Python` `C#` `GDScript` `SQL` |
| **Web & AI** | `React 19` `Next.js 15` `Node.js` `Hono` `Express` `RAG (pgvector)` `LLM Eval` `Multi-Agent Workflows` |
| **Game & Graphics** | `Unity (WebGL)` `Godot 4` `ShaderLab / HLSL` |
| **Infra & QA** | `Cloudflare Workers / Pages / D1` `Vercel` `Supabase` `GitHub Actions` `Playwright` `Vitest` |

---

## Contact

- GitHub: [@nerueldev](https://github.com/nerueldev)
<!-- 이메일이나 블로그 링크를 넣고 싶으시면 아래 주석을 해제해 추가하세요 -->
<!-- - Email: your-email@example.com -->
