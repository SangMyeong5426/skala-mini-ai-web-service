<div align="center">

# 짐싸조

**가방 사진 한 장으로 준비 상태, 예상 무게, 기내 반입 가능 여부를 한 번에 확인하는 여행 짐 검수 서비스**

SKALA Full-Stack Engineering · AI 웹 서비스 설계 Mini-project(3일) · 5조

<img alt="Java 21" src="https://img.shields.io/badge/Java-21-111113?style=flat-square&logo=openjdk&logoColor=white">
<img alt="Spring Boot 4.1.1" src="https://img.shields.io/badge/Spring%20Boot-4.1.1-6DB33F?style=flat-square&logo=springboot&logoColor=white">
<img alt="PostgreSQL 17" src="https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white">
<img alt="React 19" src="https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black">
<img alt="TypeScript 6" src="https://img.shields.io/badge/TypeScript-6.0-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="Vite 8" src="https://img.shields.io/badge/Vite-8.2-646CFF?style=flat-square&logo=vite&logoColor=white">
<img alt="OpenAI" src="https://img.shields.io/badge/AI-OpenAI%20%C2%B7%20Mock-111113?style=flat-square&logo=openai&logoColor=white">

[소개](#소개) · [동작 방식](#동작-방식) · [주요 기능](#주요-기능) · [시스템 구성](#시스템-구성) · [데이터 모델](#데이터-모델) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기) · [검증](#검증) · [측정 기록](#측정-기록) · [설계 산출물](#설계-산출물) · [팀](#팀) · [개발 타임라인](#개발-타임라인)

</div>

## 소개

짐을 다 싸고도 뭘 빠뜨렸는지 확신하지 못하는 여행자를 위한 서비스다. 짐 사진을 올리면 AI가 물품을 알아보고 내 체크리스트에 자동으로 등록한다. 빠진 준비물은 따로 추천하고, 검수 화면에서 준비 상태와 예상 무게, 물품별 반입 판정을 함께 보여 준다.

SKALA 교육 과정에서 5명이 3일 동안 만든 팀 과제이고, 목표는 AI 기능 자체보다 **AI-Ready 웹 서비스 설계**다. 나중에 실제 AI를 붙여도 화면, API, DB 구조를 다시 설계하지 않도록 AI가 들어올 자리를 미리 비워 두었다. 그 자리 가운데 사진 인식, 준비물 추천, 여행별 반입 규정 확인에는 실제 OpenAI 모델까지 연결했다.

### 풀려는 문제

| 문제 | 지금 하는 방식 | 불편한 점 |
| --- | --- | --- |
| 준비물 누락 | 블로그 체크리스트나 지난 여행 메모를 베낀다 | 여행 유형과 기간마다 목록을 새로 만들어야 한다 |
| 반복 확인 | 다 싼 가방을 몇 번씩 다시 연다 | 무엇을 넣었는지 기억나지 않는다 |
| 반입 규정 혼란 | 물품마다 검색한다 | 기내·위탁 기준이 물품과 항공사마다 달라 판단이 어렵다 |
| 초과 중량 | 공항 저울에서 처음 안다 | 그때는 이미 늦어 추가 요금을 낸다 |

### AI-Ready 4대 원칙

| 원칙 | 이 저장소에서 지킨 방법 |
| --- | --- |
| Interface First | 실제 AI든 Mock(미리 만들어 둔 응답)이든 같은 엔드포인트와 응답 스키마를 쓴다. AI를 바꿔도 화면은 고치지 않는다 |
| Structured Data | AI 출력 한 항목이 DB 한 행과 같은 모양이다. 작업 입출력은 `ai_jobs`의 `jsonb` 컬럼에 남긴다 |
| Asynchronous Pipeline | `POST /api/ai-jobs`가 `202`와 작업 ID를 바로 돌려주고, 화면은 `GET /api/ai-jobs/{jobId}`로 상태를 주기적으로 확인(폴링)한다 |
| Security & Config Isolation | API 키, 모델명, temperature를 `backend/.env`에서 읽는다. 저장소에는 `.env.example`만 있다 |

> [!NOTE]
> - 실제로 운영하는 서비스가 아니다. 시드 데이터(여행, 체크리스트, 데모 사진 2장)는 시연용이다.
> - 외부 로그인, 이메일 인증, 비밀번호 재설정, 자동 로그인, 챗봇 대화 이력 저장, 가족·단체 기능, 항공권 예약 연동, 실시간 카메라 검수는 범위 밖이다.
> - 따로 설정하지 않으면 AI는 Mock으로 동작한다. `AI_PROVIDER=openai`로 바꿔도 예상 무게(`WEIGHT_ESTIMATE`)와 여행에 연결되지 않은 챗봇 질문(`RULE_CHECK`)에는 Mock이 답한다.

## 동작 방식

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-dark.png">
  <img src="docs/images/flow.png" alt="핵심 흐름도. 로그인과 여행 등록 뒤 짐 사진을 올리면 BAG_CHECK 작업이 202로 접수되고 화면은 폴링한다. 인식 물품은 승인 없이 내 목록에 완료로 등록되고, PACKING_LIST 추천 중 고른 후보만 미완료로 추가된다. 실제 완료를 체크하면 검수 결과가 준비 상태, 무게, 규칙 엔진의 반입 판정을 보인다" width="100%">
</picture>

- **사진 물품 인식(`BAG_CHECK`)**: 백엔드가 `photoIds`로 저장된 사진을 읽어 긴 변 1024px JPEG로 줄인 뒤 모델에 보낸다. 요청 본문에 사진 파일을 넣지 않는다.
- **자동 등록**: 인식 결과 저장과 내 목록 등록(출처 `PHOTO`, 상태 `PREPARED`)을 한 트랜잭션으로 끝낸 뒤에만 작업을 `COMPLETED`로 바꾼다. 저장이 실패하면 작업은 `FAILED`로 남는다. 잘못 인식한 물품은 인식 결과 화면(S-04)에서 나중에 고친다.
- **추천(`PACKING_LIST`)**: 여행 조건, 현재 내 목록, Open-Meteo 날씨(출발일이 16일 이내면 예보, 그보다 멀면 계절 예보)를 모델에 넘겨 후보를 만든다. 추천이 나왔다고 내 목록이나 완료율이 바뀌지는 않는다. 사용자가 고른 후보만 미완료로 추가된다.
- **검수**: `GET /api/trips/{tripId}/inspection` 한 번으로 준비 상태, 예상 무게, 반입 판정을 받는다. 완료율은 내 목록의 완료 항목 수를 전체 항목 수로 나눈 값이고, 무게는 완료로 체크한 항목만 더한다.
- **반입 판정**: 규칙 엔진(`RuleEngine`)이 `transport_rules` 표로 판정한다. 모델은 물품과 속성을 뽑고 판정 이유를 설명할 뿐, 판정 결과를 정하지는 않는다.
- **서버 재검사**: OpenAI의 Structured Outputs(`strict`)는 응답의 형식만 보장한다. 그래서 서버가 `photoId`, 이름, 수량(1\~99), 신뢰도(0\~1)를 다시 검사하고 신뢰도 구간(HIGH·MEDIUM·LOW)도 직접 매긴다.

## 주요 기능

| 화면 | 이름 | 내용 |
| --- | --- | --- |
| S-00 | 로그인·회원가입 | 닉네임·아이디·비밀번호·이메일로 가입하고, 아이디·비밀번호로 로그인한다. 서버 세션과 CSRF를 쓴다 |
| S-01 | 홈 · 내 여행 | 진행 중인 여행과 지난 여행 카드 목록 |
| S-02 | 여행 등록 | 일정, 지역, 목적, 이동수단, 항공사, 가방 입력 |
| S-03 | 짐 사진 등록 | 여러 장 업로드, 미리보기, 삭제 |
| S-04 | 인식 결과 · 사후 수정 | 자동 등록된 물품, 수량, 신뢰도. 필요하면 이름·수량·연결을 고친다 |
| S-05 | 내 체크리스트 · AI 추천 | 왼쪽에 내 목록(수정, 삭제, 직접 추가, 완료 체크), 오른쪽에 추천 후보(개별·전체 추가) |
| S-06 | 검수 결과 | 준비 상태, 예상 무게, 반입 판정을 한 화면에 모아 보여 준다 |
| S-07 | 무게 상세 | 품목별 기여도, 제외 항목, 한도 비교 |
| S-08 | 반입 규정 상세 | 판정 근거, 출처, 규정 검색(조회 전용) |
| S-09 | 챗봇 | 어느 화면에서나 열 수 있는 모달. 반입 규정을 자연어로 물어본다 |
| S-10 | 여행 기록 상세 | 지난 여행 조회 |
| S-11 | 여행 일정 · 캘린더 | 날짜별 항공편, 숙소, 관광 일정 |
| S-12 | 3D 가방 정리 | 가방 단면 위에 물품을 끌어 놓아 배치하고, 정리 초기화로 되돌린다 |

화면 번호와 실제 경로의 대응표는 [`frontend/src/routes.tsx`](frontend/src/routes.tsx)의 `SCREENS`에 있다. API는 업무 26개와 인증 4개를 합쳐 30개이며, [`docs/06-api-spec.md`](docs/06-api-spec.md)에 메서드, 경로, 상태 코드를 적었다.

| AI 작업(`jobType`) | 화면 | `AI_PROVIDER=openai`일 때 |
| --- | --- | --- |
| `BAG_CHECK` 사진 물품 인식 | S-04 | 실제 비전 모델 |
| `PACKING_LIST` 추가 준비물 추천 | S-05 | 실제 LLM. Open-Meteo 날씨를 함께 넘긴다 |
| `RULE_CHECK` 반입 규정 | S-06 · S-08 · S-09 | 여행에 연결된 요청은 실제 모델이, 연결되지 않은 챗봇은 Mock이 답한다. 판정은 두 경우 모두 규칙 엔진이 한다 |
| `WEIGHT_ESTIMATE` 예상 무게 | S-06 · S-07 | 항상 Mock. 품목별 무게 범위를 서버가 더한다 |

## 시스템 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.png">
  <img src="docs/images/architecture.png" alt="시스템 구성도. React 화면이 Spring Boot 백엔드의 Spring Security, Controller·Service, Repository를 거쳐 PostgreSQL(Supabase)에 저장한다. AiJobRunner가 AI 작업을 비동기로 돌리고 AiClient가 OpenAI API 또는 Mock을 부르며 Open-Meteo 날씨를 받는다. 반입 판정은 규칙 엔진, 사진은 로컬 업로드 폴더에 둔다" width="100%">
</picture>

- AI 작업용 엔드포인트는 `POST /api/ai-jobs`와 `GET /api/ai-jobs/{jobId}` 두 개뿐이다. AI 작업이 늘어도 엔드포인트는 그대로 두고 `jobType` 값만 추가한다([ADR 0003](docs/adr/0003-ai-job-endpoint.md)).
- `AiJobRunner`는 `@Async`로 가상 스레드에서 실행된다(`spring.threads.virtual.enabled=true`).
- 실제 AI와 Mock은 환경 변수 `AI_PROVIDER` 한 줄로 바꾼다. 네트워크나 사용량 한도에 문제가 생기면 `mock`으로 되돌리고 백엔드를 다시 띄운다.
- 사진은 네트워크가 끊겨도 시연할 수 있도록 로컬 디렉터리(`UPLOAD_DIR`)에 둔다. `/uploads/**`로 오는 사진 요청도 소유권을 확인한 뒤에만 파일을 내준다.
- DB 스키마의 기준은 [`database/schema.sql`](database/schema.sql)이다. JPA는 `ddl-auto=validate`로 스키마가 맞는지 확인만 하고 테이블을 만들지 않는다.

| 영역 | 기술 |
| --- | --- |
| 화면 | React 19.2, TypeScript 6.0, Vite 8.2, React Router 7, oxlint. 상태 관리·HTTP 라이브러리 없이 `useState`·Context·`fetch`만 쓴다 |
| 백엔드 | Java 21, Spring Boot 4.1.1, Gradle 9.7.1, Spring Web MVC, Spring Data JPA, Validation, Spring Security, springdoc-openapi 3.1.0, Lombok |
| 데이터베이스 | PostgreSQL 17(Supabase 팀 공용 DB). 테스트는 인메모리 H2 |
| AI | OpenAI Chat Completions(`.env.example`의 `AI_MODEL`은 `gpt-4o-mini`), Structured Outputs. SDK 없이 `RestClient`로 직접 호출한다 |
| 외부 API | Open-Meteo(지오코딩, 16일 예보, 계절 예보). API 키가 필요 없다 |
| CI | GitHub Actions: Backend Build, Frontend Build, PR Policy, Docs Sync |

## 데이터 모델

<img src="docs/images/05-erd.png" alt="ERD. users, trips, trip_itineraries, checklist_items, item_placements, trip_photos, detected_objects, item_detections, item_rule_checks, ai_jobs와 마스터 표 item_weights, transport_rules의 관계" width="100%">

- 테이블은 12개다. 회원(`users`), 품목 무게와 반입 규정을 담은 마스터 2개(`item_weights`, `transport_rules`), 여행과 그 하위 표, AI 작업(`ai_jobs`)으로 나뉜다.
- 인식 물품(`detected_objects`)과 체크리스트 항목(`checklist_items`)은 `item_detections`로 N:M 연결한다. 항목별 반입 판정은 `item_rule_checks`에 남는다.
- `ai_jobs`는 작업 종류, 상태, 입력·출력 `jsonb`, 모델명을 남긴다. 추천 후보는 별도 표 없이 출력 JSON에 두고, 채택한 후보는 서버가 채우는 `acceptedItemId`로 체크리스트 항목과 연결한다.
- 그림 원본은 [`docs/images/05-erd.puml`](docs/images/05-erd.puml), 설명은 [`docs/05-erd.md`](docs/05-erd.md), 팀 DB용 변경분은 [`database/migrations/`](database/migrations/)에 있다.

## 저장소 구조

| 폴더 | 내용 |
| --- | --- |
| [`frontend/`](frontend/) | React + TypeScript 화면. 화면 13개와 챗봇 모달, AI 폴링 훅(`useAiJob`), 화면 단독 개발용 Mock(`VITE_USE_MOCK`) |
| [`backend/`](backend/) | Spring Boot API 서버. 도메인별 패키지(`trip`, `checklist`, `photo`, `ai`, `master` 등)와 Mock 응답(`src/main/resources/mock/`) |
| [`database/`](database/) | `schema.sql`, `seed.sql`, 마이그레이션, 데모 짐 사진 2장 |
| [`docs/`](docs/) | 설계 문서 01~07, 기능정의서, ADR, 다이어그램 |
| [`scripts/`](scripts/) | git 훅 설정, DB 비밀번호 입력, DB 확인·적용 |
| [`.github/`](.github/) | CI 4종, Issue·PR 템플릿, CODEOWNERS |

## 시작하기

Node.js 20.19 이상(또는 22.12 이상)과 JDK 21이 필요하다. 백엔드를 PostgreSQL에 연결해 띄우려면 접속 정보도 있어야 한다.

```bash
git clone https://github.com/SangMyeong5426/skala-mini-ai-web-service.git
cd skala-mini-ai-web-service
./scripts/setup-git-hooks
cp -n frontend/.env.example frontend/.env
cp -n backend/.env.example backend/.env
```

> [!IMPORTANT]
> `cp`에서 `-n`을 빼지 않는다. 빼면 이미 채운 `.env`를 덮어쓴다. `backend/.env.example`의 `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`는 비어 있어, 복사한 뒤 세 값을 채워야 `bootRun`이 뜬다. 주소는 `jdbc:postgresql://`로 시작해야 한다. 비밀번호는 `./scripts/db-password`로 넣으면 화면과 셸 기록에 남지 않는다.

| 순서 | 대상 | 명령 | 주소 |
| --- | --- | --- | --- |
| 1 | 백엔드 | `cd backend && ./gradlew bootRun` | <http://localhost:8080> |
| 1' | 백엔드(DB 없이, H2) | `cd backend && ./gradlew bootTestRun --args='--spring.profiles.active=test'` | <http://localhost:8080> |
| 2 | 화면 | `cd frontend && npm install && npm run dev` | <http://localhost:5173> |

- 로컬에 임시 DB가 필요하면 [`database/README.md`](database/README.md)의 Docker 절차(`postgres:17-alpine`, 포트 55432)를 따른다.
- 데모 계정과 시드는 [`backend/README.md`](backend/README.md)와 [`database/seed.sql`](database/seed.sql)에 있다.
- 실제 AI로 시연하려면 `backend/.env`에 `AI_PROVIDER=openai`와 `AI_API_KEY`를 넣는다. 화면이 백엔드를 부르려면 `frontend/.env`의 `VITE_USE_MOCK`이 `false`(기본값)여야 한다.

> [!WARNING]
> `./scripts/db-apply`는 팀 공용 DB의 테이블을 지우고 다시 만든다. 혼자 실행하지 않는다. OpenAI를 호출하면 요금이 붙으므로 키는 `backend/.env`에만 둔다.

### 실행 후 확인

```bash
curl -i http://localhost:8080/v3/api-docs        # 200이면 백엔드가 떴다
curl -i http://localhost:8080/api/auth/session   # 로그인 전에도 200, 로그인 여부를 돌려준다
```

Swagger UI는 <http://localhost:8080/swagger-ui.html>이다.

| 증상 | 해결 |
| --- | --- |
| `bootRun`이 `'url' must start with "jdbc"`나 DB 설정 누락 오류로 멈춘다 | `backend/.env`의 DB 세 값과 `jdbc:postgresql://` 접두사를 확인한다. DB 없이 띄우려면 `bootTestRun`을 쓴다 |
| `./scripts/check-db`가 `'jdbc:' 접두사가 없습니다`라며 멈춘다 | Supabase 대시보드의 `postgresql://` 주소를 그대로 넣었다. `jdbc:postgresql://` 형식으로 바꾼다 |
| 화면에서 CORS 오류가 난다 | `CORS_ALLOWED_ORIGINS`에 `http://localhost:5173`이 있는지 본다 |
| 8080 포트를 이미 쓰고 있다 | `bootTestRun`이라면 `--args`에 `--server.port=18080`을 더하고 접속 주소의 포트도 바꾼다 |
| 사진이 깨져 보인다 | Vite가 `/uploads` 요청을 8080으로 넘기므로 백엔드가 떠 있어야 한다. Mock 모드에서는 `database/demo-photos/`의 사진을 보여 준다 |

## 검증

| 구성 요소 | 명령 | 검증 내용 |
| --- | --- | --- |
| `backend/` | `./gradlew build` | H2로 스프링 컨텍스트, API 30개, Mock·OpenAI 응답 검증, 규칙 엔진, 세션·CSRF·소유권을 테스트한다. 외부 서비스가 필요 없다 |
| `backend/` | `./gradlew test --tests '*RealOpenAiSmokeTest*' -Dai.smoke=true` | 실제 OpenAI 호출을 손으로 점검한다. 요금이 붙으며, `ai.smoke` 값을 주지 않으면 건너뛴다 |
| `frontend/` | `npm ci && npm run build && npm run lint` | `tsc -b` 타입 검사, Vite 빌드, oxlint |
| 저장소 | PR의 CI | 브랜치 이름·PR 제목 규칙. `AGENTS.md`나 `CLAUDE.md`를 바꾼 PR에서는 두 파일이 같은지도 본다 |

## 측정 기록

저장소 문서에 남아 있는 실행 기록만 옮겼다. 인식률이나 오탐률은 재지 않았다.

| 항목 | 결과 | 출처 |
| --- | --- | --- |
| 실제 비전 모델로 데모 사진 인식 | 사진 2장에서 물품 12개를 인식했다(실패 0장). 정보가 더 필요하다는 표시(`missingInfo`)는 태블릿(배터리 정격)과 튜브형 화장품(용량)에만 붙었다. Gemini의 OpenAI 호환 엔드포인트로 돌린 2026-09-03 기록이다 | [`docs/ai-photo-recognition.md`](docs/ai-photo-recognition.md) §7 |
| 준비물 추천에 날씨를 더한 효과 | 도쿄 3박 4일 여행에서 날씨가 없을 때 후보 5개, 날씨를 더했을 때 10개(경량 패딩, 긴팔 셔츠 추가) | 같은 문서 §7 |
| 실제 OpenAI HTTP E2E | `gpt-4o-mini`로 사진 업로드 → `202` → 폴링 → 감지 4개 저장 → `PHOTO / PREPARED` 4개 자동 등록까지 통과 | [`backend/SETUP.md`](backend/SETUP.md) 8절 |

> [!NOTE]
> 사진 2장과 여행 입력 1건으로 돌려 본 결과라 정확도 측정이 아니다. 신뢰도 구간 경계값(0.80, 0.50)도 아직 조정하지 않은 초기값이다.

## 설계 산출물

| 문서 | 내용 |
| --- | --- |
| [`docs/functional-specification.md`](docs/functional-specification.md) | 기능정의서와 로그인 필수 결정 |
| [`docs/01-service-plan.md`](docs/01-service-plan.md) | 한 줄 정의, 페르소나, 범위 |
| [`docs/02-use-case.md`](docs/02-use-case.md) | Use-Case 10개와 AI 확장 지점 |
| [`docs/03-wireframe.md`](docs/03-wireframe.md) | 화면 흐름과 화면별 사양 |
| [`docs/04-architecture.md`](docs/04-architecture.md) | 시스템 구조, 인증·소유권 책임, AI-Ready 적용 지점 |
| [`docs/05-erd.md`](docs/05-erd.md) | 데이터 모델과 정규화 검토 |
| [`docs/06-api-spec.md`](docs/06-api-spec.md) | REST API 명세(FE·BE 계약) |
| [`docs/07-ai-ready.md`](docs/07-ai-ready.md) | AI 작업 4종의 프롬프트와 입출력 JSON Schema |
| [`docs/ai-photo-recognition.md`](docs/ai-photo-recognition.md) | 사진 인식 AI 발표 정리와 실행 결과 |
| [`docs/adr/`](docs/adr/) | 기술 결정 기록(백엔드 스택, 프런트엔드 스택, AI 작업 엔드포인트) |
| [`docs/checklist.md`](docs/checklist.md) | 3일 로드맵 진행 체크리스트 |

팀이 PlantUML로 그린 설계 그림이다. 원본(`.puml`)과 SVG는 [`docs/images/`](docs/images/)에 있다.

<details>
<summary>Use-Case · User Flow · 와이어프레임 · 시스템 아키텍처</summary>

<img src="docs/images/02-usecase.png" alt="Use-Case 다이어그램" width="100%">

<img src="docs/images/03-userflow.png" alt="사용자 흐름도" width="100%">

<img src="docs/images/03-wireframe-s00-s06.png" alt="S-00부터 S-06까지 와이어프레임" width="100%">

<img src="docs/images/04-architecture.png" alt="PlantUML 시스템 아키텍처" width="100%">

</details>

### 다음에 할 것

설계 문서에 남은 과제로 적어 둔 것이다.

- 서버가 재시작해도 사라지지 않는 작업 큐를 두어 `PENDING` 작업을 이어서 처리하고, AI 호출을 DB 트랜잭션 밖으로 뺀다. 지금은 AI 응답을 기다리는 동안 DB 커넥션 하나가 묶인다(커넥션 풀 기본 5개).
- 인식 정확도를 재고 신뢰도 경계값을 조정한다. 비용을 확인할 수 있게 `ai_jobs`에 토큰 수 컬럼을 추가한다.
- 무게 상세(S-07)로 들어가는 경로와, 반입 규정 상세(S-08)에서 모자란 정보를 채워 다시 판정받는 방법은 아직 정하지 않았다([`docs/03-wireframe.md`](docs/03-wireframe.md)).

## 팀

| 이름 | 역할 |
| --- | --- |
| 박상명 | PM, DevOps & Integration, API Architect, Frontend Developer |
| 최인서 | Data Architect, API Architect, Backend Developer |
| 손현아 | Data Architect, API Architect, Backend Developer |
| 문성도 | Product/UX Designer, Frontend Developer, Backend Developer |
| 박현수 | Data Architect, Frontend Developer, Product/UX Designer |

역할별 책임과 담당 산출물은 [`docs/00-team.md`](docs/00-team.md)에 있다.

### 협업 규칙

- `main`은 보호돼 있다. 작업마다 `<type>/<소문자-kebab-case>` 브랜치를 만들고 PR로 올린다. `.githooks/pre-push`가 `main` 직접 push를 막는다.
- PR 제목은 `type(scope): 요약` 형식이고 CI(PR Policy)가 브랜치 이름과 함께 검사한다. 머지는 Squash merge만 쓴다.
- 리뷰 대화를 모두 해결해야 머지할 수 있다. 승인은 필수가 아니다. 폴더별 담당자는 [`.github/CODEOWNERS`](.github/CODEOWNERS)에 있다.
- 자세한 규칙은 [`CONTRIBUTING.md`](CONTRIBUTING.md), AI 코딩 도구용 규칙은 [`AGENTS.md`](AGENTS.md)(`CLAUDE.md`와 같은 문서)에 있다.

## 개발 타임라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline.png" alt="개발 타임라인 gantt. 2026-09-02 00:23부터 09-04 14:27까지 main 커밋 60건을 설계 문서, 데이터베이스, 백엔드, 화면, 저장소 설정·CI 레인에 놓았다" width="100%">
</picture>

- main 브랜치 git 기록으로 그렸다(2026-09-04 14:27, 커밋 `b5d22a44` 기준). 커밋 60건 가운데 55건이 PR Squash merge이고 5건은 첫날 저장소를 세운 직접 커밋이다.
- 레인은 커밋이 바꾼 최상위 폴더로 나눴다. `docs/`와 `README.md`는 설계 문서, `.github/`·`.githooks/`·`scripts/`·`AGENTS.md`·`CLAUDE.md`·`CONTRIBUTING.md` 같은 루트 설정은 저장소 설정·CI로 센다. 여러 폴더를 바꾼 커밋은 각 레인에 한 번씩 센다.
- 막대는 그 레인의 첫 커밋부터 마지막 커밋까지이고, 눈금 하나가 커밋 한 건이다. 레인 아래 이름은 그 레인에 커밋한 사람이다.
