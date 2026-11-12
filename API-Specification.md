# API 명세서 — DevFlow

| 항목 | 내용 |
|------|------|
| 서비스 | DevFlow Backend (Spring Boot 3.5, Java 21) — 인증, 사용자, 프로젝트, 팀원, 업무·첨부파일 + 3차 DevOps 연동(GitHub Actions, 배포, Kubernetes, 모니터링, 장애, 프로젝트별 클라우드 연결) |
| 인증 | JWT Bearer Token (`Authorization: Bearer {accessToken}`). 인증 불필요: `/api/auth/**`, `/oauth2/**`, `/login/oauth2/**`, `/api/attachments/files/**`(서명 주소), `/actuator/health/**`, `/actuator/prometheus`, Swagger. Webhook(`/api/webhooks/**`)은 프로젝트 Webhook 토큰(`Bearer dfw_…`) |
| Base URL (로컬) | `http://localhost:8080` (Frontend 개발 서버는 `/api`, `/actuator`를 8080으로 프록시) |
| Base URL (배포) | AWS `https://devflowlab.net/api` (CloudFront → ALB → EKS), 온프렘 `http://devflow.onprem.test:30080/api` |
| 데이터 형식 | JSON (`Content-Type: application/json`), UTF-8 |
| API 문서 (Swagger) | `/swagger-ui.html`, OpenAPI JSON `/v3/api-docs` |

> **문서 기준 (최종, 2026-11-12)**
> - 0장 API 목록은 `develop` `f9e5be2`의 컨트롤러 50개 엔드포인트를 그대로 옮긴 **최종 목록**입니다.
> - 요청·응답 형식의 기준은 [Backend API 구현 목록](Backend-API-구현-목록)입니다. 이 문서 2~8장의 3차 설계안과 다르면 구현 목록을 따릅니다.
> - 2~8장 제목의 상태 표시는 최종 결과로 바꿨습니다(✅ 구현, ⛔ 미구현·범위 제외). 설계 당시 본문은 기록으로 남겨 두었습니다.
> - 2차 Wiki의 [API 명세서](API-명세서)는 2차 초안이며 실제 구현과 다른 부분이 있습니다(12장).

---

## 0. API 목록 (최종)

권한: 공개 = 인증 불필요 · 로그인 = JWT · 팀원 = 프로젝트 팀원 · OWNER = 프로젝트 소유자 · 토큰 = 프로젝트 Webhook 토큰

### 0.1 공통 · 인증 · 사용자
| Method | Path | 설명 | 권한 | ID |
|---|---|---|---|---|
| GET | `/actuator/health`, `/actuator/health/liveness`, `/actuator/health/readiness` | 헬스체크·Probe | 공개 | — |
| GET | `/actuator/prometheus` | 지표 수집 | 공개 | — |
| POST | `/api/auth/signup` | 회원가입 | 공개 | — |
| POST | `/api/auth/login` | 로그인 (Access Token 발급) | 공개 | — |
| GET | `/oauth2/authorization/{github\|google}` | 소셜 로그인 시작 (Spring Security) | 공개 | X1 |
| POST | `/api/auth/oauth/token` | 소셜 로그인 1회용 code → Access Token | 공개 | X3 |
| GET | `/api/users/me` | 내 정보 | 로그인 | — |
| GET | `/api/users/me/incidents` | 내 모든 프로젝트의 장애 (`openCount`) | 로그인 | I7 |

### 0.2 프로젝트 · 팀원 · 업무 · 첨부
| Method | Path | 설명 | 권한 | ID |
|---|---|---|---|---|
| POST | `/api/projects` | 프로젝트 생성 (만든 사람이 OWNER) | 로그인 | — |
| GET | `/api/projects` | 참여 프로젝트 목록 (`role` 포함) | 로그인 | P1 |
| GET | `/api/projects/{projectId}` | 프로젝트 상세 | 팀원 | P2 |
| POST | `/api/projects/{projectId}/members` | 팀원 등록 (이메일) | OWNER | — |
| GET | `/api/projects/{projectId}/members` | 팀원 목록 | 팀원 | — |
| POST | `/api/projects/{projectId}/tasks` | 업무 생성 | 팀원 | — |
| GET | `/api/projects/{projectId}/tasks` | 업무 목록 (검색·필터·정렬·페이지, `statusCounts`) | 팀원 | T1 |
| GET | `/api/projects/{projectId}/tasks/{taskId}` | 업무 상세 | 팀원 | — |
| PATCH | `/api/projects/{projectId}/tasks/{taskId}` | 업무 수정 | 팀원 | T4 |
| PATCH | `/api/projects/{projectId}/tasks/{taskId}/status` | 상태 변경 | 팀원 | — |
| PATCH | `/api/projects/{projectId}/tasks/{taskId}/assignee` | 담당자 변경·해제(`null`) | 팀원 | T6 |
| DELETE | `/api/projects/{projectId}/tasks/{taskId}` | 업무 삭제 (첨부파일 함께 삭제) | OWNER·담당자 | T7 |
| GET | `/api/projects/{projectId}/tasks/{taskId}/attachments` | 첨부 목록 | 팀원 | A1 |
| POST | `/api/projects/{projectId}/tasks/{taskId}/attachments` | 첨부 업로드 (multipart `file`, 10MB, 업무당 20개) | 팀원 | A2 |
| GET | `/api/projects/{projectId}/tasks/{taskId}/attachments/{attachmentId}/download` | 다운로드 주소 (5분, S3 presigned 또는 서명 주소) | 팀원 | A3 |
| GET | `/api/projects/{projectId}/tasks/{taskId}/attachments/{attachmentId}` | 파일 직접 받기 (스트리밍) | 팀원 | A5 |
| DELETE | `/api/projects/{projectId}/tasks/{taskId}/attachments/{attachmentId}` | 첨부 삭제 | 올린 사람·OWNER | A4 |
| GET | `/api/attachments/files/{token}` | 서명 주소로 파일 받기 (local·memory 저장소) | 공개(서명) | — |

### 0.3 DevOps 연동 · 운영 상태
| Method | Path | 설명 | 권한 | ID |
|---|---|---|---|---|
| POST | `/api/projects/{projectId}/integrations/github` | GitHub 저장소 연결 | OWNER | G1 |
| GET | `/api/projects/{projectId}/github/repository` | 연결 저장소 조회 (없으면 `null`) | 팀원 | G2 |
| GET | `/api/projects/{projectId}/integrations/gitlab` | GitLab 연결 (항상 `null`, 화면 호환용) | 팀원 | L2 |
| GET | `/api/projects/{projectId}/cicd/pipelines` | GitHub Actions 파이프라인 + 5단계 | 팀원 | C1 |
| GET | `/api/projects/{projectId}/deployments` | 배포 이력 | 팀원 | D1 |
| GET | `/api/projects/{projectId}/environments` | 환경 목록·요약 (`health`) | 팀원 | E1 |
| GET | `/api/projects/{projectId}/k8s/deployments` | Deployment 상태 | 팀원 | K1 |
| GET | `/api/projects/{projectId}/k8s/pods` | Pod 목록 | 팀원 | K2 |
| GET | `/api/projects/{projectId}/k8s/nodes` | 노드 상태 | 팀원 | E2 |
| GET | `/api/projects/{projectId}/k8s/hpa` | HPA 상태 | 팀원 | E3 |
| GET | `/api/projects/{projectId}/cloud/database` | DB 상태 (AWS RDS / Prometheus) | 팀원 | E4 |
| GET | `/api/projects/{projectId}/cloud/load-balancer` | 로드밸런서 상태 (AWS ALB / Prometheus) | 팀원 | E5 |
| GET | `/api/projects/{projectId}/monitoring/summary` | 요청 수·오류율·응답 시간(p95)·추이 | 팀원 | O1 |
| GET | `/api/projects/{projectId}/incidents` | 장애 목록 | 팀원 | I1 |
| PATCH | `/api/projects/{projectId}/incidents/{incidentId}/ack` | 장애 확인 | 팀원 | I2 |
| PATCH | `/api/projects/{projectId}/incidents/{incidentId}/assignee` | 장애 담당자 | 팀원 | I3 |
| PATCH | `/api/projects/{projectId}/incidents/{incidentId}/resolve` | 장애 해결 | 팀원 | I6 |

### 0.4 프로젝트별 클라우드 연결 · Webhook
| Method | Path | 설명 | 권한 | ID |
|---|---|---|---|---|
| GET | `/api/projects/{projectId}/cloud/environments` | 환경 목록 (OWNER에게 신뢰 정책 값) | 팀원 | CL1 |
| POST | `/api/projects/{projectId}/cloud/environments` | 환경 등록 (Prometheus·Kubernetes·AWS 역할) | OWNER | CL2 |
| PUT | `/api/projects/{projectId}/cloud/environments/{environmentId}` | 환경 수정 | OWNER | CL3 |
| DELETE | `/api/projects/{projectId}/cloud/environments/{environmentId}` | 환경 삭제 | OWNER | CL4 |
| POST | `/api/projects/{projectId}/cloud/environments/{environmentId}/test` | 연결 확인 | OWNER | CL5 |
| GET | `/api/projects/{projectId}/webhook-tokens` | 토큰 목록 (원문 없음) | OWNER | WT1 |
| POST | `/api/projects/{projectId}/webhook-tokens/{deployment\|alertmanager}` | 토큰 발급·재발급 (원문 1회 표시) | OWNER | WT2 |
| POST | `/api/webhooks/deployments` | 배포 기록 수신 (Argo CD PostSync·CI) | 토큰 | D3 |
| POST | `/api/webhooks/alertmanager` | Alertmanager 알림 수신 → 장애 생성·종료 | 토큰 | I5 |

### 0.5 구현하지 않은 API (범위 제외)
| API | 이유 |
|---|---|
| 프로젝트 수정·삭제, 팀원 제거·역할 변경, 프로필 수정 | 화면 없음, 3차 차별점(배포·운영 상태) 우선 |
| 토큰 갱신·로그아웃 | Access Token 1시간, 로그아웃은 Frontend 토큰 삭제로 처리 |
| GitHub 이슈·PR·커밋·브랜치, GitHub Webhook (G3~G5) | 차별점과 거리, Webhook 서명·동기화 부담 (2026-10-14 결정) |
| GitLab 연결 (L1) | 3차 CI를 GitHub Actions로 결정. L2는 항상 `null` |
| 파이프라인·배포·장애 상세, 파이프라인 승인·롤백 실행 | 목록에 필요한 값을 모두 포함, DevFlow는 조회 전용 |
| 비용 조회 (E6) | Cost Explorer 지연·요금·태깅 선행 필요 |

---

## 공통 규칙

### 성공 응답

모든 애플리케이션 API(`/api/**`)는 아래 형태로 응답합니다. (`global/response/ApiResponse.java`)

```json
{
  "success": true,
  "message": "로그인에 성공했습니다.",
  "data": { }
}
```

### 실패 응답

`BusinessException`, 요청 값 검증 실패, 처리되지 않은 예외는 아래 형태로 응답합니다. (`global/response/ErrorResponse.java`, `global/exception/GlobalExceptionHandler.java`)

```json
{
  "success": false,
  "message": "업무를 찾을 수 없습니다.",
  "code": "TASK_NOT_FOUND",
  "data": null
}
```

- 요청 값 검증(`@Valid`) 실패 시 `code`는 `INVALID_REQUEST`, `message`는 **첫 번째 실패 필드의 메시지**입니다. (예: `"이메일은 필수입니다."`)
- 오류 코드 전체는 [9장](#9-상태-코드-전체-요약)을 참고합니다.

### 인증 Header

```http
Authorization: Bearer {accessToken}
```

- Access Token 유효 시간: `JWT_EXPIRATION` (기본 3,600,000ms = 1시간)
- Token Payload: `sub` = userId, `email` 클레임
- Refresh Token은 아직 없습니다(3차 P2). 만료되면 다시 로그인합니다.

> ⚠️ **현재 동작**: 토큰이 없거나, 만료되었거나, 서명이 맞지 않으면 Spring Security 기본 동작에 따라 **본문 없는 `403 Forbidden`**이 반환됩니다(401 아님). 2차 Frontend는 `GET /api/users/me`의 401/403을 "인증 만료"로 처리하고 있습니다. 401 JSON 응답으로 바꾸는 작업은 [10장](#10-후속-논의-항목) 참고.

### 데이터 형식 규칙

| 항목 | 규칙 |
|------|------|
| ID | `Long` 숫자 (`id`, `userId`, `memberId`, `projectId`, `assigneeId`) |
| 날짜·시간 | ISO 8601 로컬 시각 문자열, 타임존 표기 없음 (예: `2026-10-12T09:30:00.123456`). DB 기준 `Asia/Seoul` |
| Enum | 대문자 문자열 (`TODO`, `IN_PROGRESS`, `DONE`, `OWNER`, `MEMBER`) |
| 빈 값 | 값이 없으면 `null` (예: 담당자 미지정 시 `assigneeId: null`) |
| 목록 | 현재 구현 API는 배열을 그대로 반환합니다. 3차에서 페이지가 필요한 목록은 [페이지 응답](#페이지-응답-3차)을 사용합니다. |

### 페이지 응답 (3차)

업무 검색, 파이프라인 목록, 배포 이력처럼 페이지가 필요한 3차 목록 API는 `data`를 아래 형태로 통일합니다(설계안).

```json
{
  "content": [ ],
  "page": 0,
  "size": 12,
  "totalElements": 37,
  "totalPages": 4
}
```

- `page`는 0부터 시작합니다. 기본 `size`는 12(화면설계서 기준), 최대 100.

### 운영 데이터 공통 규칙 (3차)

CI/CD, 배포, Kubernetes, 모니터링처럼 외부 시스템에서 가져오는 데이터는 응답에 **`collectedAt`**(Backend가 데이터를 수집한 시각)을 포함합니다. Frontend는 이 값으로 데이터 신선도를 표시합니다.

---

## 1. Health Check

Kubernetes Probe와 Prometheus 수집에 사용합니다. 인증이 필요 없고, `ApiResponse` 형식이 아닌 Spring Boot Actuator 형식으로 응답합니다.

| 용도 | 경로 | K8s 설정 (`k8s/backend/deployment.yaml`) |
|------|------|-----------------------------------------|
| Startup / Liveness | `/actuator/health/liveness` | `startupProbe`, `livenessProbe` |
| Readiness | `/actuator/health/readiness` | `readinessProbe` |
| 메트릭 | `/actuator/prometheus` | ServiceMonitor 수집 대상 |

### `GET /actuator/health/liveness`
애플리케이션 프로세스가 살아 있는지 확인합니다. 실패하면 kubelet이 컨테이너를 재시작합니다.

**응답 (200 OK)**
```json
{ "status": "UP" }
```

### `GET /actuator/health/readiness`
트래픽을 받을 준비가 되었는지 확인합니다. 실패하면 Service 엔드포인트에서 제외됩니다.

**응답 (200 OK)**
```json
{ "status": "UP" }
```

**응답 (503 Service Unavailable)** — 기동 중이거나 종료 중
```json
{ "status": "OUT_OF_SERVICE" }
```

### `GET /actuator/health`
DB 연결, 디스크 등 구성 요소별 상태를 포함한 전체 상태입니다. (`management.endpoint.health.show-details: always`)

### `GET /actuator/prometheus`
Prometheus 형식 메트릭입니다. 모든 메트릭에 `application="devflow-backend"` 태그가 붙습니다.

> 3차 템플릿의 `/health/live`, `/health/ready` 대신 Actuator 표준 경로를 사용합니다. Probe, Prometheus 설정이 이미 이 경로를 쓰고 있어 바꾸지 않습니다.

---

## 2. 인증 API

### 2.1 `POST /api/auth/signup` — 회원가입 (인증 불필요) ✅

새 사용자 계정을 만듭니다. 비밀번호는 BCrypt로 암호화해 저장합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| email | body | String | Y | 이메일 형식, 중복 불가 |
| password | body | String | Y | 8자 이상 |
| name | body | String | Y | 이름. DB 컬럼은 최대 50자인데 요청 검증이 없어 51자 이상이면 500 발생(10.1 #8) |

```json
{
  "email": "kim@devflow.dev",
  "password": "password1234",
  "name": "김석현"
}
```

**응답 (201 Created)**
```json
{
  "success": true,
  "message": "회원가입이 완료되었습니다.",
  "data": {
    "userId": 1,
    "email": "kim@devflow.dev",
    "name": "김석현"
  }
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 400 | INVALID_REQUEST | `이메일은 필수입니다.` / `올바른 이메일 형식이 아닙니다.` / `비밀번호는 필수입니다.` / `비밀번호는 최소 8자 이상이어야 합니다.` / `이름은 필수입니다.` |
| 409 | DUPLICATE_EMAIL | 이미 사용 중인 이메일 |

### 2.2 `POST /api/auth/login` — 로그인 (인증 불필요) ✅

이메일과 비밀번호를 확인하고 Access Token을 발급합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| email | body | String | Y | 이메일 형식 |
| password | body | String | Y | 비밀번호 |

```json
{
  "email": "kim@devflow.dev",
  "password": "password1234"
}
```

**응답 (200 OK)**
```json
{
  "success": true,
  "message": "로그인에 성공했습니다.",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
    "tokenType": "Bearer"
  }
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 400 | INVALID_REQUEST | 이메일·비밀번호 누락, 이메일 형식 오류 |
| 401 | INVALID_CREDENTIALS | 이메일이 없거나 비밀번호가 틀림 (보안상 구분하지 않음) |

### 2.3 `POST /api/auth/refresh` — 토큰 갱신 ⛔ 미구현

Refresh Token으로 새 Access Token을 발급합니다. 2차에서 확인된 "같은 브라우저 여러 탭 로그인 시 토큰 덮어쓰기" 문제 개선(Issue #147 4-12)과 함께 진행합니다.

- 요청: `refreshToken` (저장 방식은 HttpOnly 쿠키 또는 body 중 결정 필요)
- 응답: `accessToken`, `tokenType`
- 오류: 만료·폐기된 Refresh Token → 401 `INVALID_REFRESH_TOKEN`(안)

### 2.4 `POST /api/auth/logout` — 로그아웃 ⛔ 미구현

Refresh Token을 폐기합니다. Refresh Token 도입 전에는 Frontend에서 저장된 토큰만 삭제합니다.

---

## 3. 사용자 API

### 3.1 `GET /api/users/me` — 내 정보 조회 (인증 필요) ✅

현재 로그인한 사용자 정보를 조회합니다. Frontend는 앱 진입 시 이 API로 로그인 상태와 현재 사용자 id를 확인합니다.

**응답 (200 OK)**
```json
{
  "success": true,
  "message": "내 정보 조회에 성공했습니다.",
  "data": {
    "userId": 1,
    "email": "kim@devflow.dev",
    "name": "김석현"
  }
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 403 | (본문 없음) | 토큰 없음·만료·위조 |
| 404 | NOT_FOUND | 토큰은 유효하지만 사용자가 삭제됨 |

### 3.2 `PATCH /api/users/me` — 프로필 수정 ⛔ 미구현

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| name | body | String | N | 이름 (최대 50자) |

- 응답: 3.1과 같은 형태
- 비밀번호 변경·재설정은 3차 제외(이메일 인프라 필요)

---

## 4. 프로젝트 API

### 4.1 `POST /api/projects` — 프로젝트 생성 (인증 필요) ✅

프로젝트를 만들고, 만든 사용자를 `OWNER` 팀원으로 자동 등록합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| name | body | String | Y | 최대 100자 |
| description | body | String | N | 최대 500자 |

```json
{
  "name": "DevFlow 3차",
  "description": "온프레미스 → AWS → Terraform 단계별 구축"
}
```

**응답 (201 Created)**
```json
{
  "success": true,
  "message": "프로젝트가 생성되었습니다.",
  "data": {
    "id": 1,
    "name": "DevFlow 3차",
    "description": "온프레미스 → AWS → Terraform 단계별 구축",
    "ownerId": 1,
    "ownerName": "김석현",
    "createdAt": "2026-10-12T09:00:00",
    "updatedAt": "2026-10-12T09:00:00"
  }
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 400 | INVALID_REQUEST | `프로젝트 이름은 필수입니다.` / `프로젝트 이름은 100자 이하여야 합니다.` / `프로젝트 설명은 500자 이하여야 합니다.` |
| 404 | NOT_FOUND | 토큰의 사용자가 존재하지 않음 |

> 3차: 프로젝트 만들기 화면은 생성 후 GitHub·GitLab 연결 API(8.1, 8.3)를 이어서 호출합니다.

### 4.2 `GET /api/projects` — 참여 프로젝트 목록 (인증 필요) ✅

내가 OWNER 또는 MEMBER로 참여한 프로젝트 목록입니다. 현재 정렬·페이지는 없습니다.

**응답 (200 OK)**
```json
{
  "success": true,
  "message": "프로젝트 목록 조회에 성공했습니다.",
  "data": [
    {
      "id": 1,
      "name": "DevFlow 3차",
      "description": "온프레미스 → AWS → Terraform 단계별 구축",
      "ownerId": 1,
      "ownerName": "김석현",
      "createdAt": "2026-10-12T09:00:00"
    }
  ]
}
```

> 3차 🔴: 각 항목에 현재 사용자의 `role`(`OWNER`/`MEMBER`)을 추가합니다.

### 4.3 `GET /api/projects/{projectId}` — 프로젝트 상세 (인증 필요) ✅

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| projectId | path | Long | Y | 프로젝트 ID |

**응답 (200 OK)**
```json
{
  "success": true,
  "message": "프로젝트 조회에 성공했습니다.",
  "data": {
    "id": 1,
    "name": "DevFlow 3차",
    "description": "온프레미스 → AWS → Terraform 단계별 구축",
    "ownerId": 1,
    "ownerName": "김석현",
    "createdAt": "2026-10-12T09:00:00",
    "updatedAt": "2026-10-12T09:00:00"
  }
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 403 | FORBIDDEN | 프로젝트 팀원이 아님 |
| 404 | NOT_FOUND | 프로젝트 없음 |

> 3차 🔴: 응답에 현재 사용자의 `role`(`OWNER`/`MEMBER`)을 추가합니다. Frontend는 이 값으로 수정·삭제·팀원 관리 버튼을 제어합니다(화면설계서 2.3).

### 4.4 `PATCH /api/projects/{projectId}` — 프로젝트 수정 ⛔ 미구현

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| name | body | String | N | 최대 100자, 빈 문자열 불가 |
| description | body | String | N | 최대 500자 |

- 권한: OWNER
- 응답 (200 OK): 4.3과 같은 형태 (`role` 포함)
- 오류: 400 `INVALID_REQUEST`, 403 `FORBIDDEN`, 404 `NOT_FOUND`

### 4.5 `DELETE /api/projects/{projectId}` — 프로젝트 삭제 ⛔ 미구현

- 권한: OWNER
- 응답: `204 No Content` 또는 `200 OK` + `data: null` (팀에서 하나로 통일 필요, [10장](#10-후속-논의-항목))
- 삭제 정책: 프로젝트의 `tasks` → `project_members` → (3차 연동 테이블) → `projects` 순서로 한 트랜잭션에서 명시적으로 삭제합니다. JPA `cascade` 대신 서비스에서 명시적으로 지우는 방식을 제안합니다. ([ERD](ERD) 3장)
- 오류: 403 `FORBIDDEN`, 404 `NOT_FOUND`

---

## 5. 프로젝트 팀원 API

### 5.1 `POST /api/projects/{projectId}/members` — 팀원 등록 (인증 필요) ✅

이메일로 가입된 사용자를 `MEMBER`로 등록합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| projectId | path | Long | Y | 프로젝트 ID |
| email | body | String | Y | 등록할 사용자 이메일 |

```json
{ "email": "lee@devflow.dev" }
```

**응답 (201 Created)**
```json
{
  "success": true,
  "message": "프로젝트 팀원이 등록되었습니다.",
  "data": {
    "memberId": 2,
    "userId": 2,
    "email": "lee@devflow.dev",
    "name": "이주원",
    "role": "MEMBER"
  }
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 400 | INVALID_REQUEST | 이메일 누락·형식 오류 |
| 403 | FORBIDDEN | 요청자가 프로젝트 OWNER가 아님 (`projects.owner_id` 기준) |
| 404 | NOT_FOUND | 프로젝트 없음, 또는 해당 이메일로 가입된 사용자 없음 |
| 409 | DUPLICATE_PROJECT_MEMBER | 이미 등록된 사용자 |

### 5.2 `GET /api/projects/{projectId}/members` — 팀원 목록 (인증 필요) ✅

업무 담당자, 장애 담당자 선택에 사용합니다. 담당자 값은 `userId`입니다.

**응답 (200 OK)**
```json
{
  "success": true,
  "message": "프로젝트 팀원 목록 조회에 성공했습니다.",
  "data": [
    { "memberId": 1, "userId": 1, "email": "kim@devflow.dev", "name": "김석현", "role": "OWNER" },
    { "memberId": 2, "userId": 2, "email": "lee@devflow.dev", "name": "이주원", "role": "MEMBER" }
  ]
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 403 | FORBIDDEN | 프로젝트 팀원이 아님. **프로젝트가 없어도 403** (팀원 여부를 먼저 확인함) |

### 5.3 `DELETE /api/projects/{projectId}/members/{memberId}` — 팀원 제거 ⛔ 미구현

- 권한: OWNER. OWNER 자신은 제거할 수 없음 → 400 `CANNOT_REMOVE_OWNER`(안)
- 제거된 팀원이 담당자인 업무는 `assignee_id`를 `null`로 바꿉니다.
- 응답: 4.5와 같은 방식 / 오류: 403 `FORBIDDEN`, 404 `PROJECT_MEMBER_NOT_FOUND`

### 5.4 `PATCH /api/projects/{projectId}/members/{memberId}/role` — 역할 변경 ⛔ 미구현

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| role | body | String | Y | `OWNER` / `MEMBER` |

- 권한: OWNER
- OWNER 위임 시 `projects.owner_id`와 `project_members.role`을 함께 바꿉니다(소유자 기준을 하나로 통일하는 문제는 [ERD](ERD) 4장).
- 응답: 5.1과 같은 형태 / 오류: 400, 403, 404 `PROJECT_MEMBER_NOT_FOUND`

---

## 6. 업무 API

업무 상태: `TODO` → `IN_PROGRESS` → `DONE` (순서 제한 없이 변경 가능)

### 6.1 `POST /api/projects/{projectId}/tasks` — 업무 생성 (인증 필요) ✅

새 업무는 항상 `TODO` 상태로 만들어집니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| projectId | path | Long | Y | 프로젝트 ID |
| title | body | String | Y | 최대 100자 |
| description | body | String | N | 최대 1000자 |
| assigneeId | body | Long | N | 담당자 `userId`. 프로젝트 팀원이어야 함 |

```json
{
  "title": "로그인 API 구현",
  "description": "JWT 기반 로그인 기능 구현",
  "assigneeId": 2
}
```

**응답 (201 Created)**
```json
{
  "success": true,
  "message": "업무가 생성되었습니다.",
  "data": {
    "id": 10,
    "projectId": 1,
    "title": "로그인 API 구현",
    "description": "JWT 기반 로그인 기능 구현",
    "status": "TODO",
    "assigneeId": 2,
    "assigneeName": "이주원",
    "createdAt": "2026-10-12T09:10:00",
    "updatedAt": "2026-10-12T09:10:00"
  }
}
```

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 400 | INVALID_REQUEST | `업무 제목은 필수입니다.` / `업무 제목은 100자 이하여야 합니다.` / `업무 설명은 1000자 이하여야 합니다.` |
| 403 | FORBIDDEN | 요청자가 팀원이 아님, **또는 `assigneeId`가 팀원이 아님** (6.5와 코드가 다름, [10장](#10-후속-논의-항목)) |
| 404 | NOT_FOUND | 프로젝트 없음 |

### 6.2 `GET /api/projects/{projectId}/tasks` — 업무 목록 (인증 필요) ✅

현재는 프로젝트의 전체 업무를 **생성일 최신순** 배열로 반환합니다.

**응답 (200 OK)**
```json
{
  "success": true,
  "message": "업무 목록 조회에 성공했습니다.",
  "data": [
    {
      "id": 10,
      "projectId": 1,
      "title": "로그인 API 구현",
      "description": "JWT 기반 로그인 기능 구현",
      "status": "IN_PROGRESS",
      "assigneeId": 2,
      "assigneeName": "이주원",
      "createdAt": "2026-10-12T09:10:00",
      "updatedAt": "2026-10-12T11:00:00"
    }
  ]
}
```

**응답 (4xx)**: 403 `FORBIDDEN` — 팀원이 아님 (프로젝트가 없어도 403)

#### 3차 🟠: 검색·필터·페이지네이션 (설계안)

같은 경로에 Query Parameter를 추가합니다. 파라미터가 하나라도 있으면 [페이지 응답](#페이지-응답-3차) 형태로 반환합니다.

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| keyword | query | String | N | **제목**에서 부분 일치 검색 (대소문자 무시) |
| status | query | String | N | `TODO` / `IN_PROGRESS` / `DONE` |
| assigneeId | query | Long | N | 담당자 `userId` |
| page | query | Integer | N | 0부터, 기본 0 |
| size | query | Integer | N | 기본 12, 최대 100 |
| sort | query | String | N | `updatedAt,desc`(기본, 최근 수정순) / `createdAt,desc` / `title,asc` |

예: `GET /api/projects/1/tasks?status=IN_PROGRESS&assigneeId=2&page=0&size=12`

- 상태별 전체 건수는 `status`별 조회의 `totalElements`를 사용합니다(화면설계서 10.2).

#### 3차 🟠: 업무 응답에 GitHub 이슈·PR 정보 추가

업무 객체에 `issue`(`number`, `url`)와 `pullRequest`(`number`, `status`, `url`)를 추가합니다. 형식은 [Backend API 구현 목록 T2](Backend-API-구현-목록#t2-t3-업무-응답에-github-이슈pr-추가--p0)를 따릅니다.

> 검색·필터·페이지 응답은 `{ "tasks": [...], "totalCount": N }` 형식입니다([구현 목록 T1](Backend-API-구현-목록#t1-업무-목록--검색필터정렬페이지--p0)).

### 6.3 `GET /api/projects/{projectId}/tasks/{taskId}` — 업무 상세 (인증 필요) ✅

**응답 (200 OK)**: 6.1 응답의 `data`와 같은 형태

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 403 | FORBIDDEN | 팀원이 아님 |
| 404 | TASK_NOT_FOUND | 업무 없음, 또는 다른 프로젝트의 업무 |

### 6.4 `PATCH /api/projects/{projectId}/tasks/{taskId}/status` — 상태 변경 (인증 필요) ✅

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| status | body | String | Y | `TODO` / `IN_PROGRESS` / `DONE` |

```json
{ "status": "IN_PROGRESS" }
```

**응답 (200 OK)**: `message`는 `"업무 상태가 변경되었습니다."`, `data`는 6.1과 같은 형태

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 400 | INVALID_REQUEST | `업무 상태는 필수입니다.` |
| 403 | FORBIDDEN | 팀원이 아님 |
| 404 | TASK_NOT_FOUND | 업무 없음 |
| 500 | INTERNAL_SERVER_ERROR | 정의되지 않은 상태 값(예: `"DOING"`) — **현재 동작**, 400으로 바꿀 예정 ([10장](#10-후속-논의-항목)) |

> 3차 🟠: GitHub Webhook으로 상태가 자동 변경됩니다(8.2). 직접 변경과 자동 변경은 같은 상태 값을 사용합니다.

### 6.5 `PATCH /api/projects/{projectId}/tasks/{taskId}/assignee` — 담당자 변경 (인증 필요) ✅

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| assigneeId | body | Long | Y | 새 담당자 `userId` (프로젝트 팀원) |

```json
{ "assigneeId": 3 }
```

**응답 (200 OK)**: `message`는 `"업무 담당자가 변경되었습니다."`, `data`는 6.1과 같은 형태

**응답 (4xx)**

| 상태 | code | 상황 |
|------|------|------|
| 400 | INVALID_REQUEST | `담당자 ID는 필수입니다.` |
| 400 | INVALID_TASK_ASSIGNEE | 담당자가 프로젝트 팀원이 아님 |
| 403 | FORBIDDEN | 요청자가 팀원이 아님 |
| 404 | TASK_NOT_FOUND | 업무 없음 |

> 담당자 지정 해제(`null`)는 현재 지원하지 않습니다(`assigneeId` 필수).

### 6.6 `PATCH /api/projects/{projectId}/tasks/{taskId}` — 업무 수정 ✅ (T4, 형식은 구현 목록)

2차 Frontend에는 화면이 있지만 Backend API가 없어 새로고침하면 원래대로 돌아가는 문제를 해결합니다. 엔티티에는 `Task.update(title, description)` 메서드가 이미 있습니다.

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| title | body | String | N | 최대 100자, 빈 문자열 불가 |
| description | body | String | N | 최대 1000자 |

- 권한: 팀원(OWNER, MEMBER)
- 응답 (200 OK): 6.1과 같은 형태
- 오류: 400 `INVALID_REQUEST`, 403 `FORBIDDEN`, 404 `TASK_NOT_FOUND`

### 6.7 `DELETE /api/projects/{projectId}/tasks/{taskId}` — 업무 삭제 ✅ (T7, OWNER·담당자)

- 권한: OWNER는 가능. **MEMBER 삭제 허용 여부는 미정** → 제안: "OWNER 또는 해당 업무의 담당자"
- 연결된 GitHub 이슈 연결 정보(`external_task_links`)도 함께 삭제
- 응답: 4.5와 같은 방식 / 오류: 403 `FORBIDDEN`, 404 `TASK_NOT_FOUND`
- Frontend는 권한 정책이 확정될 때까지 삭제 버튼을 표시하지 않습니다(화면설계서 1.3).

---

## 7. 권한 규칙

| 기능 | OWNER | MEMBER | 비팀원 | 현재 판정 기준 |
|------|:-----:|:------:|:------:|----------------|
| 프로젝트 조회, 팀원 목록 | O | O | X (403) | `project_members` 존재 여부 |
| 프로젝트 수정·삭제 🔴 | O | X | X | (3차) `project_members.role` |
| 팀원 등록 | O | X | X | `projects.owner_id` |
| 팀원 제거 🔴, 역할 변경 🟡 | O | X | X | (3차) `project_members.role` |
| 업무 조회·생성·상태 변경·담당자 변경 | O | O | X | `project_members` 존재 여부 |
| 업무 수정 🔴 | O | O | X | (3차) |
| 업무 삭제 🔴 | O | 미정 | X | (3차) |
| GitHub·GitLab 연결 등록·해제 🟠 | 제안: O | 제안: X | X | (3차, 미정) |
| CI/CD·배포·K8s·모니터링·장애 조회 🟠 | O | O | X | (3차) |
| 장애 확인·담당자 지정 🟠 | 제안: O | 제안: O | X | (3차, 미정) |

- 3차에서는 서비스마다 흩어진 권한 확인을 `ProjectAuthorizationService`(`validateProjectMember`, `validateProjectOwner`, `validateTaskAccess`)로 모으는 것을 검토합니다(Issue #147 4-3).
- 권한이 미정인 기능은 Frontend가 버튼을 모두에게 보여 주고 Backend의 403을 처리합니다(화면설계서 2.3).

---

## 8. 3차 DevOps 연동 API (설계 기록 → 최종은 0.3·0.4)

> ⚠️ 이 장의 경로·필드는 초기 설계안입니다. **실제 구현 형식은 [Backend API 구현 목록](Backend-API-구현-목록) 4~6장**(Frontend 3차 구현 기준)을 따릅니다. 아래의 연동 원칙(인증 정보, 권한 최소화, 캐싱, 장애 격리)은 그대로 유효합니다.

Frontend는 GitHub, GitLab, Kubernetes, Prometheus에 **직접 접근하지 않고** Backend API만 호출합니다. Backend의 연동 계층은 아래 원칙을 따릅니다.

| 원칙 | 내용 |
|------|------|
| 인증 정보 | 외부 서비스 토큰은 평문 저장 금지. 우선 환경변수·Kubernetes Secret에 둔 **서비스 공용 토큰**을 사용하고, 프로젝트별 토큰은 필요할 때 암호화 저장 |
| 권한 최소화 | Kubernetes는 조회 전용 ServiceAccount + Role(`get`, `list`만), GitHub·GitLab 토큰은 읽기 범위만 |
| 캐싱 | 외부 조회 결과는 짧게 캐싱(예: 15~30초)하고 `collectedAt`에 수집 시각 표시 |
| 장애 격리 | 외부 호출에 타임아웃을 두고, 실패하면 502 `EXTERNAL_API_ERROR`(안)로 응답해 다른 화면에 영향을 주지 않음 |
| 실행 기능 | 파이프라인 승인, 롤백 실행은 3차에서 제공하지 않음(조회 전용) |

### 8.1 GitHub 저장소 연동 ✅ (연결·조회만, 이슈·PR ⛔)

| Method | Path | 설명 |
|--------|------|------|
| POST | `/api/projects/{projectId}/integrations/github` | 저장소 연결 등록 |
| GET | `/api/projects/{projectId}/github/repository` | 연결 저장소 정보 |
| GET | `/api/projects/{projectId}/github/issues` | 이슈 목록 (`state=open` 기본, `page`, `size`) |
| POST | `/api/projects/{projectId}/github/issues/{issueNumber}/tasks` | 이슈를 업무로 변환 |
| GET | `/api/projects/{projectId}/github/pulls` | PR 목록 |
| GET | `/api/projects/{projectId}/github/commits` | 커밋 목록 |
| GET | `/api/projects/{projectId}/github/branches` | 브랜치 목록 |

**연결 등록 요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| repositoryUrl | body | String | Y | 예: `https://github.com/{owner}/{repo}` (서버에서 owner/repo로 분리 저장) |

- 접근 토큰 입력 여부는 미정입니다. 제안: **입력받지 않음** — 공개 저장소는 토큰 없이, 비공개 저장소는 서버 공용 토큰(Secret)으로 조회. 이렇게 하면 프로젝트 만들기 화면에 토큰 칸이 필요 없습니다.

**저장소 응답 필드**: `owner`, `name`, `fullName`, `htmlUrl`, `private`, `connectedAt`

**이슈 응답 필드**: `number`, `title`, `state`(`OPEN`/`CLOSED`), `htmlUrl`, `authorLogin`, `createdAt`, `linkedTaskId`(이미 업무로 변환된 경우)

**이슈 → 업무 변환**
- 이슈 제목·본문으로 업무를 만들고(`TODO`), 이슈 번호·URL을 연결 정보로 저장합니다.
- 이미 변환된 이슈는 409 `DUPLICATE_TASK_LINK`(안)
- 응답: 6.1과 같은 형태 + `github` 필드

**커밋·PR 응답**: 작성자 `githubLogin`을 포함하고, DevFlow 팀원과 연결되면 `memberId`도 포함합니다(Issue #147 Backend 확인 결과). 3차 화면에서는 작성자를 표시하지 않습니다.

### 8.2 GitHub Webhook ⛔ 미구현

`POST /api/webhooks/github` — GitHub 서버가 호출하는 전용 API (JWT 인증 대신 서명 검증)

| 항목 | 내용 |
|------|------|
| 검증 | `X-Hub-Signature-256` HMAC 검증, 실패 시 401 |
| 중복 방지 | `X-GitHub-Delivery` ID 저장 후 같은 ID는 무시 |
| 대상 이벤트 | `issues`, `pull_request`, `push` |
| 응답 | 처리 결과와 관계없이 빠르게 `202 Accepted` (실패는 로그로 기록) |

**자동 상태 변경 규칙 (설계안)**

| 이벤트 | 업무 상태 |
|--------|-----------|
| 이슈 생성 후 업무로 연결 | `TODO` |
| 연결된 업무 번호가 들어간 브랜치 생성·커밋 (예: `feature/#15-...`, 커밋 메시지 `#15`) | `IN_PROGRESS` |
| 연결된 PR Merge | `DONE` |

### 8.3 GitLab 프로젝트 연동 ⛔ 미구현 (L2 조회는 항상 null)

CI/CD 파이프라인을 어느 GitLab 프로젝트에서 조회할지 저장합니다(Frontend 건의 → Backend 확정).

| Method | Path | 설명 |
|--------|------|------|
| POST | `/api/projects/{projectId}/integrations/gitlab` | 연결 등록 (`projectPath` 예: `root/devflow`, 또는 `gitlabProjectId`) |
| GET | `/api/projects/{projectId}/integrations/gitlab` | 연결 조회 → `gitlabProjectId`, `projectPath`, `webUrl`, `connectedAt` |
| DELETE | `/api/projects/{projectId}/integrations/gitlab` | 연결 해제 |

- 연결되지 않은 상태에서 CI/CD API를 호출하면 404 `INTEGRATION_NOT_FOUND`(안) → Frontend는 "연결되지 않은 상태" 화면을 표시합니다.
- ⚠️ 3차 CI/CD 도구를 GitHub Actions로 바꾸면 이 API는 **GitHub Actions 워크플로 실행 조회**로 대체합니다. 경로(`/cicd/...`)와 응답 형태는 같게 유지해 Frontend 영향이 없도록 합니다.

### 8.4 CI/CD 파이프라인 ✅ (GitHub Actions)

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/projects/{projectId}/cicd/pipelines?page=0&size=12` | 파이프라인 목록 ([페이지 응답](#페이지-응답-3차)) |
| GET | `/api/projects/{projectId}/cicd/pipelines/{pipelineId}` | 파이프라인 상세 |

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| pipelineId | Long | 파이프라인 번호 |
| status | String | `RUNNING` / `SUCCESS` / `FAILED` / `CANCELED` / `PENDING` |
| branch | String | 실행 브랜치 |
| commitSha | String | 커밋 SHA (짧은 형태 `shortSha`도 포함) |
| commitMessage | String | 커밋 메시지 (제공 여부 미정, 없으면 `null`) |
| startedAt, finishedAt | String | 시작·완료 시각 |
| stages | Array | `[{ "name": "build", "status": "SUCCESS" }, ...]` — build, test, image, verify, deploy |
| webUrl | String | 원본 파이프라인 링크 |
| collectedAt | String | 수집 시각 |

### 8.5 배포 이력 ✅

`Git Commit SHA → Container Image → Kubernetes Deployment` 관계를 추적합니다.

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/projects/{projectId}/deployments?page=0&size=12` | 배포 이력 ([페이지 응답](#페이지-응답-3차)) |
| GET | `/api/projects/{projectId}/deployments/{deploymentId}` | 배포 상세 |

**응답 필드**: `deploymentId`, `environment`(`dev`/`prod`), `service`(`backend`/`frontend`), `commitSha`, `imageTag`, `revision`, `status`(`SUCCEEDED`/`FAILED`/`IN_PROGRESS`/`ROLLED_BACK`), `deployedAt`, `collectedAt`

### 8.6 Kubernetes 상태 ✅ (Prometheus 경유)

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/projects/{projectId}/k8s/deployments` | Deployment별 레플리카 상태 |
| GET | `/api/projects/{projectId}/k8s/pods` | Pod 목록 |

**Deployment 응답 필드**: `name`, `namespace`, `desiredReplicas`, `readyReplicas`, `availableReplicas`, `updatedReplicas`, `image`, `collectedAt`

**Pod 응답 필드**: `name`, `status`(`Running`/`Pending`/`Failed`/`Succeeded`/`Unknown`), `ready`(Boolean), `restartCount`, `image`, `createdAt`, `collectedAt`

- Backend Pod의 ServiceAccount에 namespace 한정 조회 권한만 부여합니다(`pods`, `deployments`의 `get`, `list`).
- 파드별 CPU·메모리, 파드 로그 조회는 3차에서 제공하지 않습니다.

### 8.7 모니터링 요약 ✅

`GET /api/projects/{projectId}/monitoring/summary?range=1h`

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| range | query | String | N | `1h` / `6h` / `24h`(화면설계서 기준). 없으면 현재 값만 반환 |

**응답 (200 OK) 예시**
```json
{
  "success": true,
  "message": "모니터링 요약 조회에 성공했습니다.",
  "data": {
    "current": {
      "cpuUsage": 0.42,
      "memoryUsageBytes": 512000000,
      "httpRequestsPerSecond": 12.5,
      "httpErrorRate": 0.004,
      "responseTimeP95Ms": 180,
      "replicas": { "desired": 2, "ready": 2 },
      "podStatus": { "running": 2, "pending": 0, "failed": 0 }
    },
    "series": {
      "range": "1h",
      "stepSeconds": 60,
      "cpuUsage": [{ "t": "2026-10-12T09:00:00", "v": 0.38 }],
      "memoryUsageBytes": [{ "t": "2026-10-12T09:00:00", "v": 498000000 }],
      "httpErrorRate": [{ "t": "2026-10-12T09:00:00", "v": 0.0 }],
      "responseTimeP95Ms": [{ "t": "2026-10-12T09:00:00", "v": 170 }]
    },
    "collectedAt": "2026-10-12T10:00:05"
  }
}
```

- 데이터 출처: `Application → Actuator(/actuator/prometheus) → Prometheus → DevFlow Backend`. `series`는 Prometheus Range Query로 만듭니다.
- `range`가 없으면 `series`는 `null`입니다.

### 8.8 장애 (Incident) ✅

Prometheus Alertmanager 알림을 DevFlow 장애로 기록하고, 확인(ACK)과 담당자 지정을 합니다.

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/projects/{projectId}/incidents?status=OPEN` | 장애 목록 (`status` 필터 선택) |
| GET | `/api/projects/{projectId}/incidents/{incidentId}` | 장애 상세 |
| PATCH | `/api/projects/{projectId}/incidents/{incidentId}/ack` | 확인 처리 (`OPEN` → `ACKNOWLEDGED`) |
| PATCH | `/api/projects/{projectId}/incidents/{incidentId}/assignee` | 담당자 변경 (`{ "assigneeId": 2 }`, 팀원 `userId`) |

**상태 흐름**: `OPEN` → `ACKNOWLEDGED` → `RESOLVED`

**응답 필드**: `incidentId`, `title`, `status`, `severity`(`CRITICAL`/`WARNING`/`INFO`), `source`(예: `ALERTMANAGER`), `occurredAt`, `acknowledgedAt`, `resolvedAt`, `assigneeId`, `assigneeName`

- 수집 방식(제안): Alertmanager Webhook receiver → `POST /api/webhooks/alertmanager`(내부 전용)로 받아 저장, Alertmanager가 `resolved`를 보내면 자동으로 `RESOLVED` 처리
- 오류: 이미 처리된 장애 ACK → 409 `INVALID_INCIDENT_STATUS`(안), 담당자가 팀원이 아님 → 400 `INVALID_INCIDENT_ASSIGNEE`(안)

---

## 9. 상태 코드 전체 요약

### 9.1 오류 코드 (최종, `global/exception/ErrorCode.java`)

모든 오류는 `{ "success": false, "code": "...", "message": "...", "data": null }` 형식입니다.

| 상태 | code | 메시지 |
|---|---|---|
| 400 | INVALID_REQUEST | 잘못된 요청입니다. (필드별 검증 메시지, 잘못된 JSON·enum·path 값 포함) |
| 400 | INVALID_TASK_ASSIGNEE | 프로젝트에 참여하지 않은 사용자는 담당자로 지정할 수 없습니다. |
| 400 | INVALID_INCIDENT_ASSIGNEE | 프로젝트에 참여하지 않은 사용자는 장애 담당자로 지정할 수 없습니다. |
| 400 | INVALID_REPOSITORY_URL | 저장소 주소는 https://github.com/{owner}/{repo} 형식이어야 합니다. |
| 400 | REPOSITORY_NOT_ACCESSIBLE | 저장소가 없거나 접근할 수 없습니다. |
| 400 | INVALID_OAUTH_CODE | 로그인 시간이 지났어요. 다시 로그인해 주세요. |
| 400 | INVALID_CLOUD_TARGET | 연결할 수 없는 주소입니다. (메타데이터·루프백 등 SSRF 차단) |
| 400 | ATTACHMENT_LIMIT_EXCEEDED | 첨부파일 개수 제한을 넘었습니다. |
| 401 | UNAUTHORIZED | 로그인이 필요하거나 만료되었습니다. 다시 로그인해 주세요. |
| 401 | INVALID_CREDENTIALS | 이메일 또는 비밀번호가 올바르지 않습니다. |
| 401 | INVALID_WEBHOOK_TOKEN | Webhook 인증 토큰이 없거나 올바르지 않습니다. |
| 403 | FORBIDDEN | 접근 권한이 없습니다. |
| 404 | NOT_FOUND | 요청한 리소스를 찾을 수 없습니다. |
| 404 | PROJECT_NOT_FOUND | 프로젝트를 찾을 수 없습니다. |
| 404 | USER_NOT_FOUND | 해당 사용자를 찾을 수 없습니다. |
| 404 | PROJECT_MEMBER_NOT_FOUND | 프로젝트 멤버를 찾을 수 없습니다. |
| 404 | TASK_NOT_FOUND | 업무를 찾을 수 없습니다. |
| 404 | INCIDENT_NOT_FOUND | 장애를 찾을 수 없습니다. |
| 404 | ENVIRONMENT_NOT_FOUND | 설정되지 않은 환경입니다. |
| 404 | CLOUD_NOT_CONNECTED | 클라우드 환경이 연결되지 않았습니다. 프로젝트 설정에서 연결해 주세요. |
| 404 | ATTACHMENT_NOT_FOUND | 첨부파일을 찾을 수 없습니다. (만료·위조된 다운로드 주소 포함) |
| 405 | METHOD_NOT_ALLOWED | 지원하지 않는 요청 방식입니다. |
| 409 | DUPLICATE_EMAIL | 이미 사용 중인 이메일입니다. |
| 409 | DUPLICATE_PROJECT_MEMBER | 이미 프로젝트에 등록된 사용자입니다. |
| 409 | INVALID_INCIDENT_STATUS | 이미 해결된 장애는 변경할 수 없습니다. |
| 409 | DUPLICATE_ENVIRONMENT | 같은 이름의 환경이 이미 있습니다. |
| 413 | ATTACHMENT_TOO_LARGE | 파일이 너무 큽니다. |
| 500 | INTERNAL_SERVER_ERROR | 서버 내부 오류가 발생했습니다. |
| 502 | EXTERNAL_API_ERROR | 외부 시스템에서 정보를 가져오지 못했습니다. (GitHub·Prometheus·AWS 호출 실패) |
| 502 | ATTACHMENT_STORAGE_ERROR | 파일 저장소에 문제가 있어 처리하지 못했습니다. |
| 504 | EXTERNAL_API_TIMEOUT | 외부 시스템 응답이 늦어 정보를 가져오지 못했습니다. |

---

## 10. 후속 논의 항목

> 2026-11-12 기준: 10.1의 1~4, 6~8은 모두 반영했습니다(M2 PR #15, BE-A PR #19, T6 PR #33). 5번(OWNER 판정 기준 통일)은 역할 변경 API를 만들지 않아 현행 유지. 10.2는 [Backend API 구현 목록](Backend-API-구현-목록) 7장에서 확정했고, 10.3의 CI/CD 도구는 GitHub Actions로 결정했습니다. AWS RDS의 DB 이름은 Terraform 기본값 `deflow_db`를 그대로 씁니다.

### 10.1 현재 코드의 개선 필요 사항 (Backend, 김석현)

| # | 내용 | 영향 | 제안 | 시점 |
|---|------|------|------|------|
| 1 | 인증 실패가 본문 없는 403으로 응답됨 | Frontend가 "권한 없음"과 "로그인 만료"를 구분하지 못함 | `AuthenticationEntryPoint`를 등록해 401 + `UNAUTHORIZED` JSON 반환. Frontend의 `/users/me` 403 처리도 함께 수정 | M2 |
| 2 | 잘못된 JSON, 잘못된 enum 값, 잘못된 path 타입이 500으로 응답됨 | 사용자 실수가 서버 오류로 기록됨 | `HttpMessageNotReadableException`, `MethodArgumentTypeMismatchException`을 400 `INVALID_REQUEST`로 처리 | M2 |
| 3 | 팀원이 아닌 담당자 지정 시 생성(6.1)은 `FORBIDDEN`, 변경(6.5)은 `INVALID_TASK_ASSIGNEE` | 같은 상황에 다른 코드 | 둘 다 400 `INVALID_TASK_ASSIGNEE`로 통일 | 3차 P0 |
| 4 | 존재하지 않는 프로젝트를 조회할 때 API마다 403/404가 다름 | Frontend 오류 처리 분기 | 팀원 여부 확인 전 프로젝트 존재 확인 → 404 `PROJECT_NOT_FOUND` | 3차 P0 |
| 5 | OWNER 판정 기준이 두 군데(`projects.owner_id`, `project_members.role`) | 역할 변경 시 불일치 가능 | `project_members.role`로 통일 | 3차 P2(역할 변경 전) |
| 6 | 담당자 해제(`assigneeId: null`) 불가 | 담당자 지정 취소 불가 | 6.5에서 `null` 허용 여부 결정 | 3차 |
| 7 | `/actuator/health`가 인증 없이 세부 정보(DB 등)를 노출 | 내부 구성 노출 | `show-details: when-authorized`로 변경 (Probe 경로에는 영향 없음) | M2 |
| 8 | 회원가입 `name`에 길이 검증이 없음 (DB는 50자) | 51자 이상 입력 시 500 | `@Size(max = 50)` 추가 | M2 |

### 10.2 Frontend 확인 요청에 대한 Backend 제안 (화면설계서 10.2)

| 질문 | Backend 제안 | 상태 |
|------|--------------|------|
| GitHub·GitLab 연결 시 접근 토큰을 입력받는지 | 입력받지 않음. 서버 공용 토큰(Secret) 사용 | 회의 확정 필요 |
| `monitoring/summary`의 `range` 허용 값 | `1h`, `6h`, `24h` | 제안 |
| 파이프라인·배포 응답에 커밋 메시지 포함 | 파이프라인은 포함 시도, 없으면 `null` | 제안 |
| 목록 응답에 전체 건수·페이지 수 포함 | 포함 (`totalElements`, `totalPages`) | 제안 |
| 업무 목록 `sort` 허용 값 | `updatedAt,desc`(기본), `createdAt,desc`, `title,asc` | 제안 |
| 상태별 업무 전체 건수 | `status`별 조회의 `totalElements` 사용 | 제안 |
| Alertmanager와 장애 상태 동기화 | `resolved` 알림이 오면 자동 `RESOLVED` | 제안 |
| 업무 삭제의 MEMBER 권한 | OWNER 또는 해당 업무 담당자 | 회의 확정 필요 |
| 연결 등록·해제, 장애 확인·담당자 지정 권한 | 연결 등록·해제는 OWNER, 장애 확인·담당자 지정은 팀원 전체 | 회의 확정 필요 |
| 3차 신규 API 오류 코드 | 9.2 표 | 제안 |
| 삭제 API 응답 코드 | `200 OK` + `data: null`로 통일 (기존 `ApiResponse` 형식 유지) | 제안 |

### 10.3 3차 일정·구조에 따른 확인 사항

- 3차 CI/CD 도구 결정(GitHub Actions 또는 GitLab)에 따라 8.3, 8.4의 조회 대상이 바뀝니다. 경로와 응답 형태는 유지합니다.
- 3차는 온프레미스(kubeadm) → AWS → Terraform 순서로 환경이 바뀌므로, 8.5~8.7의 Kubernetes·Prometheus 접속 정보는 환경변수로 받습니다.
- `k8s/backend/configmap.yaml`의 `DB_URL` DB 이름이 `deflow_db`로 되어 있어 의도한 이름인지 확인이 필요합니다.

---

## 11. 환경 변수

> 최종 환경변수(Secret·ConfigMap 구분, AWS 값)는 [Backend 배포 설정](Backend-배포-설정)을 기준으로 합니다. 아래 표는 2차 기준 기록입니다.

| 변수 | 기본값 (local 프로필) | 설명 |
|------|----------------------|------|
| SPRING_PROFILES_ACTIVE | `local` | `local` / `dev` / `prod` |
| SERVER_PORT | `8080` | 서버 포트 |
| DB_URL | `jdbc:postgresql://localhost:5432/devflow` | dev/prod는 필수 |
| DB_USERNAME | `devflow` | dev/prod는 필수 |
| DB_PASSWORD | (local 개발용 기본값) | dev/prod는 필수, Secret으로 주입 |
| JWT_SECRET | (공개된 기본값 있음) | **dev/prod는 반드시 Secret으로 주입**. 기본값 제거 예정 |
| JWT_EXPIRATION | `3600000` | Access Token 유효 시간(ms) |

- 템플릿: `backend/.env.example`, Kubernetes는 `k8s/backend/configmap.yaml` + `secret.example.yaml`
- 3차 추가 예정(안): `GITHUB_TOKEN`, `GITHUB_WEBHOOK_SECRET`, `GITLAB_URL`, `GITLAB_TOKEN`, `PROMETHEUS_URL`, `K8S_NAMESPACE`

---

## 12. 2차 명세서 초안과 다른 점

2차 Wiki [API 명세서](API-명세서)는 구현 전에 쓴 초안이라 실제 코드와 다릅니다. Frontend 연동은 이 문서를 기준으로 합니다.

| 항목 | 2차 초안 | 실제 구현 (이 문서) |
|------|----------|---------------------|
| 업무 ID 필드 | `taskId` | `id` |
| 업무 내용 필드 | `content` | `description` |
| 업무 작성자 | `creator` 객체 | 없음 (작성자 저장 안 함) |
| 업무 담당자 | `assignee` 객체 (`userId`, `name`) | `assigneeId`, `assigneeName` |
| 프로젝트 소유자 | 객체 형태 | `ownerId`, `ownerName` |
| 로그아웃 API | 있음 | 없음 (3차 P2) |
| 프로젝트 수정·삭제, 팀원 삭제 | 있음 | 없음 (3차 P0) |
| 인증 실패 | 401 | 본문 없는 403 (10.1 #1) |

---

## 변경 이력

| 날짜 | 내용 | 작성 |
|------|------|------|
| 2026-11-12 | **최종 갱신**: 0장을 실제 50개 엔드포인트·권한 목록으로 교체, 미구현 API와 이유 정리(0.5), 2~8장 상태 표시를 최종 결과로, 9.1 오류 코드를 최종 `ErrorCode` 31개로 교체, 10·11장 안내 | 김석현 |
| 2026-10-14 | 3차 API 형식을 [Backend API 구현 목록](Backend-API-구현-목록)으로 일원화 (6.2, 8장 안내 추가) | 김석현 |
| 2026-10-12 | 3차 최초 작성: 구현 API를 `develop`(`858bdad`) 코드 기준으로 정리, 3차 API 설계안 반영(2차 Issue #147, 3차 화면설계서) | 김석현 |
