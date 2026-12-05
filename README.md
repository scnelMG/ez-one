<p align="center">
  <img src="./docs/assets/brand/ez-one-readme-logo.png" alt="EZ-ONE 실제 서비스 로고" width="520" />
</p>

# EZ-ONE

<p align="center">취업 준비 워크스페이스 · Spring Boot · Vue 3 · Chrome Extension · MySQL</p>

<p align="center">
  <strong>채용 공고 저장부터 자기소개서 준비까지 한곳에서 관리하는 취업 준비 워크스페이스</strong>
</p>

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?logo=springboot&logoColor=white)](./backend)
[![Vue](https://img.shields.io/badge/Vue%203-Frontend-4FC08D?logo=vuedotjs&logoColor=white)](./frontend)
[![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?logo=googlechrome&logoColor=white)](./extension)
[![Portfolio](https://img.shields.io/badge/Portfolio-Service%20Project-2ea44f)](./docs/37_final-submission-report.md)

## 개인 기여

**박민규 · 로그인·온보딩, Chrome Extension, Notion 연동 구현**

로그인·온보딩과 Chrome 확장 프로그램의 공고 저장·서류 입력 보조를 구현했다. 로그인 후 원래 공고 탭으로 복귀하고, Notion에 공고를 동기화하도록 연결했다. 팀 전체 기능과 세부 분담은 [팀과 담당 역할](#팀과-담당-역할)에 정리했다.

| 담당 | 직접 구현한 내용 | 코드·검증 근거 |
| --- | --- | --- |
| 로그인·확장 프로그램 연결 | 웹 로그인에 원래 공고와 탭 정보를 전달하고, 세션 저장 뒤 공고 탭으로 복귀하도록 연결했다 | [확장 프로그램 인증](extension/src/shared/auth/extensionAuth.js) |
| 인증 상태·오류 처리 | 같은 세션의 동시 인증 갱신 요청을 공유하고, 인증 거절과 일시적 네트워크·서버 오류를 구분했다 | [인증 회귀 테스트](extension/tests/extensionAuth.test.js) |
| Notion 연동 | 공고 중심 `JOB_ONLY` 동기화를 서비스 흐름에 연결했다 | [연동 서비스](backend/src/main/java/com/ezone/backend/service/NotionIntegrationService.java) |

**설계 사례 — 연결 오류를 로그아웃으로 처리하지 않았다.** 인증 갱신이 401·403으로 거절되면 해당 세션을 정리하지만, 네트워크·일시적 서버 오류에는 저장된 세션을 보존한다. 이전 요청의 실패로 새 로그인 세션이 삭제되지 않도록 현재 refresh token도 대조한다. 해당 경계 조건은 위 인증 테스트에서 확인할 수 있다.

<p align="center">
  <a href="./docs/presentations/ez-one-final-presentation.pdf">최종 발표 자료 보기</a>
</p>

> **공개 데모 접속 불가 (2026-12-05 확인)**
>
> 기존 운영 주소 `ez-one.o-r.kr`에 HTTP와 HTTPS로 접속할 수 없어 배포 복구를 보류했다. Chrome 확장 프로그램의 로그인과 공고 저장도 운영 서버 연결이 필요하다. 프로젝트는 아래 실제 화면, [최종 발표 PDF](./docs/presentations/ez-one-final-presentation.pdf), [로컬 실행 안내](#로컬-실행)에서 확인할 수 있다. [운영 서버 점검 및 TLS 복구 절차](./docs/tls-renewal.md)

<p align="center">
  <img src="./docs/assets/presentation/ez-one-dashboard-final-presentation.png" alt="최종 발표자료에 수록된 EZ-ONE 실제 대시보드 화면" width="960" />
</p>

<p align="center"><sub>최종 발표자료에 수록된 실제 서비스 대시보드 화면</sub></p>

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 문제 | 채용 공고, 자기소개서 초안, 반복 입력 서류 정보가 여러 서비스에 흩어져 지원 준비 맥락이 끊기는 문제. 사전 설문 76명 중 66명(86.8%)이 공고 정보를 옮겨 적는 일이 번거롭다고 응답 |
| 해결 | 공고를 중심으로 공고 저장 → 장바구니 → 워크스페이스 → 자기소개서·참고자료·서류 정보 → Notion 동기화를 연결 |
| 기간·대회 | 2026.01–06 · SSAFY 1학기 프로젝트 |
| 성과 | SSAFY 1학기 프로젝트 경진대회 최우수상 |
| 팀 | 이은재 · 박민규 (2명) |
| 박민규 담당 | 로그인·온보딩 · Chrome Extension · Notion 연동 ([개인 기여](#개인-기여)) |
| 핵심 구현 | Spring Boot API, Vue SPA, Chrome Extension, MySQL/Flyway, Google OAuth, Notion `JOB_ONLY` 동기화 |
| 검증 이력 | 2026-12-05 [로컬 실행 검증](#로컬-실행-검증-결과)에서 백엔드 기동과 브라우저 핵심 흐름을 확인했다. 2026-11-19 `extensionAuth.test.js` 17개 재실행 통과 |
| 배포 | EC2/Nginx/systemd 배포 이력 · 공개 데모 접속 불가 (2026-12-05 확인) |
| 발표 자료 | [최종 발표 PDF](./docs/presentations/ez-one-final-presentation.pdf) · [PPTX](./docs/presentations/ez-one-final-presentation.pptx) |

## 프로젝트 소개

EZ-ONE은 취업 준비자가 여러 채용 공고와 지원 준비 과정을 공고 단위로 관리할 수 있도록 만든 서비스다.

사용자는 관심 공고를 저장하고, 공고별 워크스페이스에서 자기소개서 문항, 초안, 참고자료, 기업 정보, 반복 입력하는 서류 정보를 함께 관리할 수 있다. Chrome Extension은 지원 사이트에서 공고를 빠르게 저장하고, 저장된 문서 프로필을 지원 페이지 입력 보조에 사용할 수 있게 한다.

이 저장소는 최종 제출 기능, 아키텍처, 요구사항 추적, 테스트 근거, 발표 자료를 함께 확인할 수 있도록 정리한 포트폴리오 버전이다.

## 설계 의도

- **공고 단위 워크스페이스**: 채용 공고와 자기소개서, 참고자료, 반복 입력 정보를 한 맥락에서 관리한다.
- **입력 반복 최소화**: 문서 프로필과 Chrome Extension을 이용해 사용자가 반복 입력하는 지원 정보를 재사용한다.
- **근거 기반 준비**: 공고별 JD, 뉴스, DART, 인재상 정보를 연결해 자기소개서 작성의 참고 맥락을 남긴다.

## 핵심 흐름

```text
Google 로그인 → 온보딩 → 공고 저장 → 장바구니 → 지원 워크스페이스
→ 자기소개서·참고자료·서류 정보 → Notion JOB_ONLY 동기화
```

<p align="center">
  <img src="./docs/assets/presentation/ez-one-extension-flow-final-presentation.png" alt="최종 발표자료에 수록된 Chrome Extension 공고 저장과 장바구니 연동 화면" width="960" />
</p>

<p align="center"><sub>최종 발표자료에 수록된 실제 Chrome Extension 공고 저장·장바구니 연동 흐름</sub></p>

현재 배포 준비 기준은 위 P1 흐름이다. 문서에 남아 있는 P2/IA 기능은 명시적으로 승인되기 전까지 운영 기능으로 홍보하거나 활성화하지 않는다.

## 발표 자료

| 자료 | 설명 |
| --- | --- |
| [최종 발표 PDF](./docs/presentations/ez-one-final-presentation.pdf) | GitHub에서 바로 열어볼 수 있는 발표 자료 |
| [최종 발표 PPTX](./docs/presentations/ez-one-final-presentation.pptx) | 편집 가능한 원본 발표 파일 |

## 팀과 담당 역할

최종 발표자료의 역할 분담을 기준으로 정리했다.

| 구성원 | 담당 기능 |
| --- | --- |
| 이은재 | 기획 문서 작성, 공고 장바구니·지원 상태 관리, 워크스페이스·자소서 버전 관리, 참고자료·서류 정보 관리, 대시보드·취업 스터디 구현 |
| 박민규 | 설계 문서 작성, 로그인·온보딩, Mattermost 추천 공고, 서류 자동 입력·Chrome Extension, Notion·마이페이지, 과거 지원 내역 구현 |

## 주요 기능

| 영역 | 내용 |
| --- | --- |
| 인증/계정 | Google OAuth 로그인, JWT access token, HttpOnly refresh cookie, 로그아웃, 현재 사용자 조회/수정 |
| 온보딩/마이페이지 | 희망 직무, 기업 유형, 역량, 기술 스택, SSAFY 여부 등 사용자 프로필 관리 |
| 메인 대시보드 | 지원 현황 요약, 상태 카드, 작성 중 지원서, 공고 바구니 이동 |
| 공고 바구니 | 직접 입력 또는 Chrome Extension으로 저장한 공고 목록, 검색/정렬/상태 변경, 삭제/복구 |
| 워크스페이스 | 공고 기본 정보, 자기소개서 문항/초안, 자동 저장, 버전 생성/비교 |
| 참고자료 | JD, 뉴스, DART, 인재상, 자유 메모 등 공고별 참고자료 CRUD |
| 문서 프로필 | 기본 정보, 학력, 경력, 프로젝트, 자격증, 수상/교육 등 반복 입력 정보 관리 |
| Chrome Extension | 지원 사이트 공고 추출, 미리보기, 직무 선택, 공고 저장, 로그인 오류 안내 |
| Extension 입력 보조 | 저장된 문서 프로필을 지원 페이지 입력칸에 사용자가 실행하는 방식으로 자동 입력 |
| Notion 연동 | Notion OAuth 연결, `JOB_ONLY` 범위 공고 동기화, 동기화 로그 |

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Spring Boot, Spring MVC, Spring Security, JWT, MyBatis |
| Frontend | Vue 3, Vite, Vue Router, Pinia, Axios |
| Extension | Chrome Extension, Vite |
| Database | MySQL, Flyway |
| External | Google OAuth2, Notion API |
| Deploy | AWS EC2, Nginx, systemd |

## 저장소 구조

| 경로 | 설명 |
| --- | --- |
| `backend/` | Spring Boot REST API, 인증/인가, MyBatis mapper, 외부 API 연동 |
| `frontend/` | Vue 3 앱, 라우터, Pinia store, API client, 화면 컴포넌트 |
| `extension/` | Chrome Extension popup, content script, 공고 추출과 입력 보조 |
| `docs/` | 요구사항, 화면 설계, API 명세, ERD, 테스트 계획, 최종 제출 보고서, 발표 자료, 릴리즈 문서 |
| `infra/` | EC2, systemd, Nginx 배포/운영 설정 |
| `scripts/` | 로컬 검증, 보안/환경 검사, artifact packaging, deploy/rollback/canary 보조 스크립트 |
| `tools/` | 로컬 개발, 데이터 수집, 검증 보조 스크립트 |

## 로컬 실행

### 실행 전 준비

아래 명령은 **Windows PowerShell** 기준이다. JDK 17, Node.js/npm, 실행 중인 MySQL이 필요하다.

1. [Backend 환경 변수 예시](./backend/.env.example), [Frontend 환경 변수 예시](./frontend/.env.example), [Extension 환경 변수 예시](./extension/.env.example)를 각 폴더의 `.env`로 복사한다. 기존 `.env`가 있으면 덮어쓰지 않는다.
2. `backend/.env`에 DB 접속 정보와 서로 다른 `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`을 입력한다.
3. 빈 MySQL DB와 계정·권한을 준비한다. 예시 파일의 `FLYWAY_ENABLED=true`로 첫 기동 시 Flyway가 스키마를 생성한다. `schema-mysql.sql`을 먼저 수동 실행하지 않는다. 기존 DB는 [DB 마이그레이션 정책](./docs/34_database-migration-policy.md)을 확인한다.
4. Notion 연동을 시험할 때는 Notion OAuth 설정과 Base64로 인코딩한 32바이트 `NOTION_TOKEN_ENCRYPTION_KEY`가 추가로 필요하다. 실제 `.env`와 키는 커밋하지 않는다.

환경 변수와 포트 기준은 [로컬 개발 문서](./docs/17_tech-stack-and-local-development.md)에서 확인할 수 있다.

### Google OAuth 키 없이 이메일로 실행

이메일 회원가입과 로그인은 Google OAuth 키 없이 사용할 수 있다. `npm run dev`는 시작할 때 Google 관련 환경 변수가 비어 있지 않은지 확인하므로, 복사한 `.env`에서 해당 줄을 아래 로컬 검증용 값으로 바꾼다.

`backend/.env`

```dotenv
GOOGLE_CLIENT_ID=ez-one-local-smoke.invalid
GOOGLE_CLIENT_SECRET=local-smoke-placeholder
```

`frontend/.env`

```dotenv
VITE_GOOGLE_CLIENT_ID=ez-one-local-smoke.invalid
VITE_GOOGLE_REDIRECT_URI=http://localhost:5173/login/callback
```

아래 [Backend](#backend)와 [Frontend](#frontend) 명령으로 서버를 띄운 뒤 `http://localhost:5173`에서 **이메일로 로그인**을 선택한다. 처음에는 **회원가입** 탭에서 이름, 이메일, 비밀번호로 계정을 만든다. 이후 같은 계정으로 로그인할 수 있다.

Google 로그인도 사용하려면 백엔드의 client ID와 secret을 실제 값으로 바꾸고, 프론트엔드의 client ID와 redirect URI를 Google OAuth 설정과 일치시킨다.

아래 실행 명령은 각각 저장소 루트에서 시작하는 별도 터미널 기준이다.

### Backend

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

### Frontend

```powershell
cd frontend
npm ci
npm run dev
```

`npm run dev`는 [로컬 개발 스크립트](./tools/start-local-dev.ps1)를 실행해 MySQL·환경 변수를 확인하고, Backend가 꺼져 있으면 함께 시작한다. Backend를 별도 실행했다면 기존 서버를 사용한다. Frontend만 실행하려면 `npm run dev:vite`를 사용한다.

### Chrome Extension

```powershell
cd extension
npm ci
npm run build:local
```

빌드 후 Chrome에서 `chrome://extensions`를 열고 개발자 모드를 켠 뒤 `extension/dist`를 로드한다. 운영 배포용 zip은 `npm run package` 또는 릴리즈 artifact packaging 스크립트로 만든다.

### 로컬 실행 검증 결과

2026-12-05에 `fcfdb0d` 기준으로 위 실행 절차를 확인했다. Windows PowerShell, JDK 17, Node.js 22, MySQL 8.4를 사용했다. 기존 DB와 격리된 빈 MySQL 인스턴스를 사용했고, Google OAuth 설정에는 로컬 검증용 임시 값을 넣어 이메일 로그인으로 진행했다.

| 항목 | 확인 결과 |
| --- | --- |
| 백엔드·DB | `mvnw.cmd spring-boot:run`으로 기동했다. Flyway 마이그레이션 42개가 적용됐고, `http://localhost:8080/api/health`가 HTTP 200을 반환했다. |
| 웹앱 | `npm run dev`로 `http://localhost:5173`에 접속했다. Chrome에서 이메일 회원가입 → 온보딩 건너뛰기 → 공고 직접 추가 → 자동 생성된 워크스페이스 열기를 확인했다. 새 브라우저 세션에서 다시 로그인해도 저장한 공고가 표시됐다. |
| Chrome 확장 프로그램 | `npm run build:local`로 빌드하고 `extension/dist`를 Chrome에 로드해 팝업과 백그라운드 서비스 워커를 확인했다. |
| 테스트 | `npm test`로 프론트엔드 255개, 확장 프로그램 369개가 통과했다. |

Google OAuth·Notion 실계정 연동, 확장 프로그램의 외부 채용 사이트 공고 저장, 백엔드 전체 테스트는 `fcfdb0d` 검증 범위에 포함하지 않았다.

#### 이메일 인증 재검증

2026-12-05에 `6cf5b41`의 [Google OAuth 키 없이 이메일로 실행](#google-oauth-키-없이-이메일로-실행) 절차를 따랐다. README의 OAuth 예시 값과 빈 MySQL 8.4.9로 `mvnw.cmd spring-boot:run`, `npm ci`, `npm run dev`를 실행했다. Flyway 마이그레이션 42개가 적용됐고, `/api/health`는 HTTP 200을 반환했다.

- Chrome에서 이메일로 회원가입했다. `POST /api/auth/signup`이 HTTP 200을 반환했고, 온보딩을 건너뛴 뒤 대시보드가 열렸다.
- 새 Chrome 세션에서 같은 이메일로 로그인했다. `POST /api/auth/login`과 `GET /api/me`가 HTTP 200을 반환했고, 같은 계정과 저장된 프로필을 확인했다.
- 브라우저에서 관찰한 Google OAuth 엔드포인트 요청은 0건이었다. 전체 테스트 스위트는 이번 재검증에서 다시 실행하지 않았다.

## 검증과 배포

[Tests CI](https://github.com/scnelMG/ez-one/actions/workflows/tests.yml)는 매 push·PR에서 Backend·Frontend·Extension 테스트를 실행한다. Backend는 비어 있는 MySQL 8.4에서 Flyway 마이그레이션 후 이메일 회원가입·로그인·인증 사용자 조회까지 검사한다. Google OAuth·Notion 실제 계정 연동과 운영 배포 검증은 별도다. 아래 6월 결과는 당시 이력이며, 현재 커밋 결과는 CI 로그와 Backend 테스트 artifact를 기준으로 확인한다.

전체 릴리즈 검증은 다음 명령으로 실행한다.

```powershell
.\scripts\release-local-gate.ps1
```

실제 배포 전에는 릴리즈 증적 파일의 공백을 먼저 확인한다.

```powershell
.\scripts\show-release-evidence-gaps.ps1 -EvidenceFile .\release-artifacts\<release-id>\release-evidence.json
```

이 보고서는 `Suggested next commands`와 `First next command`를 출력해, 누락된 증적을 채운 뒤에만 최종 Go/No-go 판단으로 넘어가도록 안내한다.

로컬 실행, 배포 절차, 운영 검증 기준은 별도 문서로 분리했다.

- [릴리즈 준비 QA](./docs/38_release-readiness-qa.md)
- [첫 배포 가이드](./docs/42_first-deployment-ko.md)
- [운영 배포 런북](./docs/39_production-deployment-runbook.md)

### 검증 근거 — 2026-06-30 기록

아래는 [릴리즈 준비 QA](./docs/38_release-readiness-qa.md)에 남은 2026-06-30의 로컬 코드·패키징 검증 기록이다. 현재 커밋의 재검증 결과나 현재 서비스 가용성을 뜻하지 않는다.

| 영역 | 확인 결과 |
| --- | --- |
| Backend | 231 tests · 실패 0 · 오류 0 · skip 2 · 패키징 통과 |
| Frontend | 39 files · 244 tests · production build 통과 |
| Chrome Extension | 16 files · 320 tests · production/local build 통과 |
| 당시 운영 배포 판정 | 2026-06-30 기록상 EC2, 운영 환경 변수, DB 복구 리허설, 실제 연동 smoke, canary 증거가 없어 No-go |

## 공개 범위와 제한

- 실제 `.env`, token, OAuth secret, API key, 개인 데이터는 저장소에 포함하지 않는다.
- 설계 문서에만 남은 기능은 현재 구현 기능으로 소개하지 않는다.
- 운영 배포 여부는 릴리즈 문서와 검증 결과를 기준으로 확인한다.
- README의 화면은 실제 최종 발표자료에서 추출한 이미지이며, 임의로 생성한 이미지를 사용하지 않는다.

## 주요 문서

| 목적 | 문서 |
| --- | --- |
| 요구사항 | [docs/04_requirements.md](./docs/04_requirements.md) |
| 화면 설계 | [docs/09_screen-design.md](./docs/09_screen-design.md) |
| 기능 명세 | [docs/10_feature-spec.md](./docs/10_feature-spec.md) |
| ERD | [docs/12_erd.md](./docs/12_erd.md) |
| API 명세 | [docs/13_api-spec.md](./docs/13_api-spec.md) |
| 테스트 계획 | [docs/21_test-plan.md](./docs/21_test-plan.md) |
| 요구사항 추적 | [docs/23_traceability.md](./docs/23_traceability.md) |
| 기술 스택/로컬 개발 | [docs/17_tech-stack-and-local-development.md](./docs/17_tech-stack-and-local-development.md) |
| 첫 배포 한국어 실행 가이드 | [docs/42_first-deployment-ko.md](./docs/42_first-deployment-ko.md) |
| 배포 초보자 가이드 | [docs/41_beginner-deployment-guide.md](./docs/41_beginner-deployment-guide.md) |
| 운영 배포 런북 | [docs/39_production-deployment-runbook.md](./docs/39_production-deployment-runbook.md) |

## 이용 안내

이 저장소는 포트폴리오·학습 기록 열람을 위해 공개한다. 코드·문서·이미지의 재사용, 수정, 배포는 사전 문의가 필요하다.
