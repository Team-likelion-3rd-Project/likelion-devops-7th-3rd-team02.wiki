# Backend API 구현 목록

DevFlow는 프로젝트·업무 관리와 **GitHub 개발 활동 → CI/CD → 배포 → Kubernetes 운영 → 모니터링·장애**를 한 화면에서 이어 보는 DevOps 통합 프로젝트 관리 시스템을 목표로 합니다. 이 페이지는 그 목표를 위해 **Backend가 구현해야 하는 API 전체**와, 각 API가 Frontend와 맞춰야 하는 요청·응답 형식을 정리한 구현 기준 문서입니다.

| 항목 | 내용 |
|------|------|
| 기준 코드 | `develop` `f6966da` (Backend 2차 구현 + Frontend 3차 화면, PR #13) |
| 근거 자료 | Frontend 호출 코드 `frontend/src/api/*.ts`, 응답 타입 `frontend/src/types/*.ts`, 목 응답 `frontend/src/mocks/*.ts` · 화면설계서 `docs/frontend/Frontend_Design_Phase3.md` (3차 Issue #5, #12) · 2차 레포 Issue #147 `[DOCS] 3차 기획 논의` · Wiki [API Specification](API-Specification), [ERD](ERD) |
| 작성 | @alberione1110 (2026-10-14) |

> **원칙: Frontend가 이미 구현한 형식을 계약으로 삼습니다.**
> Frontend 화면 6종이 목 데이터로 완성되어 있으므로, 경로·필드명·상태 값은 Frontend 코드에 맞추고 Backend가 그 형식으로 응답합니다. Frontend 변경이 필요한 곳은 [7장](#7-frontend-변경-요청)에 따로 적었습니다(1건).
> [API Specification](API-Specification)의 3차 설계안(6.2 추가 필드, 8장) 중 이 문서와 다른 부분은 **이 문서가 우선**합니다.

---

## 0. 요약

| 구분 | 개수 | 내용 |
|------|------|------|
| ✅ 구현 완료, 그대로 사용 | 8 | 회원가입, 로그인, 내 정보, 팀원 등록·목록, 업무 상태·담당자 변경(응답 업무 객체에 이슈·PR 필드만 추가), 헬스체크 |
| 🔧 구현됨, 변경 필요 | 6 | 프로젝트 생성·목록·상세(`role` 추가), 업무 목록(검색·필터·페이지 + 응답 형식), 업무 생성·상세(이슈·PR 필드) |
| 🆕 신규, Frontend가 호출 | 15 | 업무 수정, GitHub 연동 4, GitLab 연동 2, 파이프라인, 배포, K8s 2, 모니터링, 장애 3 |
| 🆕 신규, Backend 전용 | 2 | GitHub Webhook, Alertmanager Webhook |
| 🆕 신규, 화면 없음 (#147 계획) | 7 | 프로젝트 수정·삭제, 팀원 제거·역할 변경, 업무 삭제, 프로필 수정, GitLab 연결 해제 |
| ⏸ 후순위 | 9 | 토큰 갱신·로그아웃, PR·커밋·브랜치 조회, 파이프라인·배포·장애 상세, GitHub 로그인 |
| 🛠 공통 개선 | 5 | 401 인증 응답, 400 입력 오류 처리, 오류 코드 정리, 외부 연동 계층, 시간 형식 |

**우선순위 기준**
- **P0** Frontend가 지금 호출하는데 Backend에 없거나 형식이 다른 API (화면이 실제 데이터로 동작하는 데 필요)
- **P1** DevOps 연동 핵심 (3차 차별점: CI/CD·배포·K8s·모니터링·장애를 DevFlow에서 보기)
- **P2** 화면은 없지만 기본 기능으로 필요한 API, 자동화
- **P3** 선택 기능

---

## 1. 전체 API 목록

| # | 기능 | Method | Path | Frontend 호출 위치 | 우선순위 | 상태 |
|---|------|--------|------|-------------------|----------|------|
| A1 | 회원가입 | POST | `/api/auth/signup` | 회원가입 화면 | — | ✅ |
| A2 | 로그인 | POST | `/api/auth/login` | 로그인 화면 | — | ✅ |
| A3 | 내 정보 | GET | `/api/users/me` | 앱 진입, 대시보드 | — | ✅ |
| A4 | 토큰 갱신 | POST | `/api/auth/refresh` | — | P3 | ⏸ |
| A5 | 로그아웃 | POST | `/api/auth/logout` | — (Frontend는 토큰 삭제로 처리) | P3 | ⏸ |
| A6 | 프로필 수정 | PATCH | `/api/users/me` | — (화면 없음) | P2 | 🆕 |
| P1 | 프로젝트 생성 | POST | `/api/projects` | 프로젝트 만들기 모달 | P0 | 🔧 응답에 `role` |
| P2 | 프로젝트 목록 | GET | `/api/projects` | 사이드바, 대시보드 | P0 | 🔧 응답에 `role` |
| P3 | 프로젝트 상세 | GET | `/api/projects/{projectId}` | 프로젝트 전환 | P0 | 🔧 응답에 `role` |
| P4 | 프로젝트 수정 | PATCH | `/api/projects/{projectId}` | — (화면 미정) | P2 | 🆕 |
| P5 | 프로젝트 삭제 | DELETE | `/api/projects/{projectId}` | — (화면 미정) | P2 | 🆕 |
| M1 | 팀원 등록 | POST | `/api/projects/{projectId}/members` | 팀원 모달 (OWNER) | — | ✅ |
| M2 | 팀원 목록 | GET | `/api/projects/{projectId}/members` | 팀원 모달, 담당자 선택 | — | ✅ |
| M3 | 팀원 제거 | DELETE | `/api/projects/{projectId}/members/{memberId}` | — (화면 미정) | P2 | 🆕 |
| M4 | 역할 변경 | PATCH | `/api/projects/{projectId}/members/{memberId}/role` | — (화면 미정) | P2 | 🆕 |
| T1 | 업무 목록·검색 | GET | `/api/projects/{projectId}/tasks` | 작업 보드, 대시보드(내 작업) | **P0** | 🔧 검색·필터·페이지·응답 형식 |
| T2 | 업무 상세 | GET | `/api/projects/{projectId}/tasks/{taskId}` | 상세 패널 | P0 | 🔧 이슈·PR 필드 |
| T3 | 업무 생성 | POST | `/api/projects/{projectId}/tasks` | 업무 추가 | P0 | 🔧 이슈·PR 필드 |
| T4 | 업무 수정 | PATCH | `/api/projects/{projectId}/tasks/{taskId}` | 업무 수정 모달 | **P0** | 🆕 |
| T5 | 상태 변경 | PATCH | `/api/projects/{projectId}/tasks/{taskId}/status` | 업무 수정 모달 | — | ✅ |
| T6 | 담당자 변경 | PATCH | `/api/projects/{projectId}/tasks/{taskId}/assignee` | 업무 수정 모달 | — | ✅ |
| T7 | 업무 삭제 | DELETE | `/api/projects/{projectId}/tasks/{taskId}` | — (권한 확정 후 버튼 추가) | P2 | 🆕 |
| G1 | GitHub 저장소 연결 | POST | `/api/projects/{projectId}/integrations/github` | 프로젝트 만들기, CI/CD 미연결 화면 | P1 | 🆕 |
| G2 | GitHub 저장소 조회 | GET | `/api/projects/{projectId}/github/repository` | CI/CD 화면 | P1 | 🆕 |
| G3 | GitHub 이슈 목록 | GET | `/api/projects/{projectId}/github/issues` | 이슈 가져오기 모달 | P1 | 🆕 |
| G4 | 이슈 → 업무 변환 | POST | `/api/projects/{projectId}/github/issues/{issueId}/tasks` | 이슈 가져오기 모달 | P1 | 🆕 |
| G5 | GitHub Webhook | POST | `/api/webhooks/github` | — (GitHub 서버가 호출) | P2 | 🆕 |
| G6 | PR 목록 | GET | `/api/projects/{projectId}/github/pulls` | — (3차 화면 미사용) | P3 | ⏸ |
| G7 | 커밋 목록 | GET | `/api/projects/{projectId}/github/commits` | — (3차 화면 미사용) | P3 | ⏸ |
| G8 | 브랜치 목록 | GET | `/api/projects/{projectId}/github/branches` | — (3차 화면 미사용) | P3 | ⏸ |
| L1 | GitLab 연결 | POST | `/api/projects/{projectId}/integrations/gitlab` | 프로젝트 만들기, CI/CD 미연결 화면 | P1 | 🆕 |
| L2 | GitLab 연결 조회 | GET | `/api/projects/{projectId}/integrations/gitlab` | CI/CD 화면 | P1 | 🆕 |
| L3 | GitLab 연결 해제 | DELETE | `/api/projects/{projectId}/integrations/gitlab` | — (3차 화면 미사용) | P2 | 🆕 |
| C1 | 파이프라인 목록 | GET | `/api/projects/{projectId}/cicd/pipelines` | CI/CD 화면 | P1 | 🆕 |
| C2 | 파이프라인 상세 | GET | `/api/projects/{projectId}/cicd/pipelines/{pipelineId}` | — (목록에 단계 포함) | P3 | ⏸ |
| D1 | 배포 이력 | GET | `/api/projects/{projectId}/deployments` | CI/CD 화면, 대시보드(최근 배포) | P1 | 🆕 |
| D2 | 배포 상세 | GET | `/api/projects/{projectId}/deployments/{deploymentId}` | — | P3 | ⏸ |
| K1 | K8s Deployment 상태 | GET | `/api/projects/{projectId}/k8s/deployments` | 모니터링 화면 | P1 | 🆕 |
| K2 | Pod 목록 | GET | `/api/projects/{projectId}/k8s/pods` | 모니터링 화면 | P1 | 🆕 |
| O1 | 모니터링 요약·추이 | GET | `/api/projects/{projectId}/monitoring/summary` | 모니터링 화면 | P1 | 🆕 |
| I1 | 장애 목록 | GET | `/api/projects/{projectId}/incidents` | 모니터링, 대시보드(장애 배너) | P1 | 🆕 |
| I2 | 장애 확인 | PATCH | `/api/projects/{projectId}/incidents/{incidentId}/ack` | 모니터링 화면 | P1 | 🆕 |
| I3 | 장애 담당자 변경 | PATCH | `/api/projects/{projectId}/incidents/{incidentId}/assignee` | 모니터링 화면 | P1 | 🆕 |
| I4 | 장애 상세 | GET | `/api/projects/{projectId}/incidents/{incidentId}` | — | P3 | ⏸ |
| I5 | Alertmanager Webhook | POST | `/api/webhooks/alertmanager` | — (Alertmanager가 호출) | P1 | 🆕 |
| X1 | GitHub 계정 로그인 | GET | `/api/auth/oauth/github/authorize`, `/callback` | — | P3 | ⏸ |
| H1 | 헬스체크 | GET | `/actuator/health`, `/liveness`, `/readiness` | 2차 상태 화면 | — | ✅ |

> ✅ API의 요청·응답 필드(`email`, `memberId` 등)와 오류 코드는 [API Specification](API-Specification) 1~6장에 정의되어 있습니다.

---

## 2. 공통 계약

### 2.1 응답 형식
모든 `/api/**` 응답은 기존 `ApiResponse`를 그대로 씁니다. Frontend는 `response.data.data`를 읽고, 실패하면 `message`를 화면에 표시합니다. **Frontend는 오류 `code`로 분기하지 않으므로**, 오류 시 사용자에게 보여 줄 `message`를 반드시 채웁니다.

```json
{ "success": true, "message": "...", "data": { } }
{ "success": false, "message": "이미 업무로 가져온 이슈입니다.", "code": "DUPLICATE_TASK_LINK", "data": null }
```

### 2.2 목록 응답 형식
페이지가 있는 목록은 `data`를 객체로 감싸고 `totalCount`를 넣습니다(Frontend `PipelineListResponse`, `DeploymentListResponse` 형식).

```json
{ "pipelines": [ ], "totalCount": 37, "collectedAt": "2026-10-14T13:00:05+09:00" }
```

| API | 목록 키 | totalCount | collectedAt |
|-----|---------|:----------:|:-----------:|
| 업무 목록 T1 | `tasks` | O | X |
| 파이프라인 C1 | `pipelines` | O | O |
| 배포 D1 | `deployments` | O | O |
| K8s Deployment K1 | `deployments` | X | O |
| Pod K2 | `pods` | X | O |
| 장애 I1, 팀원 M2, 프로젝트 P2, 이슈 G3 | (배열 그대로) | X | X |

- `page`는 0부터, `size` 기본값은 화면 기준(업무 12, 대시보드 3, 현재 상태 1), 최대 100.

### 2.3 시간 형식
- 3차 신규 API의 시각은 **오프셋을 포함한 ISO 8601**로 보냅니다(예: `2026-10-14T13:00:05+09:00`). 외부 시스템(GitHub, GitLab, Prometheus)은 UTC로 시간을 주기 때문에, 오프셋이 없으면 Frontend가 9시간 차이로 표시할 수 있습니다.
- 기존 API(`createdAt`, `updatedAt`)는 지금처럼 오프셋 없는 서버 시각(Asia/Seoul)을 유지합니다. Frontend `Date` 파싱으로 둘 다 처리됩니다.

### 2.4 외부 시스템 미연결 시
| 상황 | 응답 |
|------|------|
| GitHub·GitLab이 연결되지 않은 프로젝트의 G2, L2 조회 | `200` + `data: null` (Frontend가 "연결되지 않음" 화면 표시) |
| GitLab 미연결 프로젝트의 C1, D1 조회 | `200` + 빈 목록(`[]`, `totalCount: 0`) |
| GitHub 미연결 프로젝트의 G3 조회 | `200` + `[]` |
| 외부 시스템 호출 실패·시간 초과 | `502` `EXTERNAL_API_ERROR` / `504` `EXTERNAL_API_TIMEOUT` + 사용자용 `message` |

### 2.5 권한 (제안, 팀 확정 필요)
| 기능 | OWNER | MEMBER |
|------|:-----:|:------:|
| 조회 전체 (업무, CI/CD, 배포, K8s, 모니터링, 장애) | O | O |
| 업무 생성·수정·상태·담당자 변경 | O | O |
| 업무 삭제 | O | 담당자 본인만 |
| 팀원 등록·제거·역할 변경, 프로젝트 수정·삭제 | O | X |
| GitHub·GitLab 연결 등록·해제 | O | X |
| 이슈 → 업무 변환 | O | O |
| 장애 확인·담당자 지정 | O | O |

권한이 없으면 `403` `FORBIDDEN` + `message: "이 작업은 프로젝트 OWNER만 할 수 있습니다."`처럼 이유를 적습니다.

---

## 3. 기존 API 변경 (🔧)

### P1~P3. 프로젝트 응답에 `role` 추가 — P0
`POST /api/projects`, `GET /api/projects`, `GET /api/projects/{projectId}`의 각 프로젝트에 **현재 로그인한 사용자의 역할**을 추가합니다. Frontend는 이 값으로 OWNER 전용 버튼(팀원 추가 등)을 제어합니다(`types/project.ts`).

```json
{
  "id": 1,
  "name": "DevFlow 서비스",
  "description": "팀 작업과 배포 상태를 함께 보는 프로젝트",
  "ownerId": 2,
  "ownerName": "김민호",
  "createdAt": "2026-10-07T09:00:00",
  "updatedAt": "2026-10-14T12:30:00",
  "role": "MEMBER"
}
```

- 목록(P2)에는 현재 `updatedAt`이 없지만, 상세와 같은 형태로 맞춰 넣습니다.
- `role`은 `project_members.role`에서 가져옵니다.
- **완료 조건**: 세 API 응답 모두 `role`이 포함되고, OWNER·MEMBER 계정으로 각각 확인

### T1. 업무 목록 — 검색·필터·정렬·페이지 — P0
`GET /api/projects/{projectId}/tasks?keyword=&status=&assigneeId=&sort=updatedAt,desc&page=0&size=12`

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| keyword | String | **제목**에서 부분 일치 검색, 대소문자 무시 |
| status | String | `TODO` / `IN_PROGRESS` / `DONE` |
| assigneeId | Long | 담당자 `userId` (대시보드 "내 작업"은 내 `userId`로 호출) |
| sort | String | `updatedAt,desc`(기본). 허용: `updatedAt,desc`, `createdAt,desc`, `title,asc` |
| page, size | Integer | 기본 0, 12 |

**응답 data** — [7장](#7-frontend-변경-요청) 변경 반영 후
```json
{
  "tasks": [ { /* T2 업무 객체 */ } ],
  "totalCount": 37
}
```

- 구현: Spring Data `Pageable` + `Specification`(또는 QueryDSL) 조합, 조회 인덱스는 [ERD](ERD) 2장
- **완료 조건**: 키워드·상태·담당자 조합 조회, `totalCount`가 필터 결과 전체 건수와 일치, Postman 테스트 추가

### T2, T3. 업무 응답에 GitHub 이슈·PR 추가 — P0
업무 객체(목록, 상세, 생성, 수정, 상태·담당자 변경 응답 모두)에 `issue`, `pullRequest`를 추가합니다(`types/task.ts`). 연결이 없으면 `null`입니다.

```json
{
  "id": 47,
  "projectId": 1,
  "title": "작업 목록 검색과 필터",
  "description": null,
  "status": "IN_PROGRESS",
  "assigneeId": 1,
  "assigneeName": "이지민",
  "createdAt": "2026-10-14T11:40:00",
  "updatedAt": "2026-10-14T12:40:00",
  "issue": { "number": 47, "url": "https://github.com/{owner}/{repo}/issues/47" },
  "pullRequest": { "number": 61, "status": "IN_REVIEW", "url": "https://github.com/{owner}/{repo}/pull/61" }
}
```

| 필드 | 값 |
|------|----|
| `pullRequest.status` | `OPEN` / `IN_REVIEW` / `MERGED` ([6.2](#62-github-pr--pullrequeststatus) 변환 규칙) |

- 데이터 출처: [ERD](ERD) 4.2 `external_task_links`
- 목록 조회 시 업무마다 GitHub를 호출하지 않도록, 링크 테이블에 저장된 값을 응답합니다(Webhook으로 갱신).

---

## 4. 신규 API 상세 (🆕 Frontend 호출)

### T4. 업무 수정 — P0
`PATCH /api/projects/{projectId}/tasks/{taskId}`

```json
{ "title": "로그인 API 구현", "description": "JWT 기반 로그인" }
```

| 필드 | 필수 | 규칙 |
|------|------|------|
| title | Y | 1~100자 (Frontend는 항상 보냄) |
| description | N | 최대 1000자, 빈 문자열이면 `null`로 저장 |

- 응답: T2 업무 객체 / 권한: 팀원 / 오류: 400, 403, 404 `TASK_NOT_FOUND`
- 엔티티에 `Task.update(title, description)`이 이미 있음
- **완료 조건**: 수정 후 새로고침해도 유지(2차에서 새로고침하면 원래대로 돌아가던 문제 해결)

### G1. GitHub 저장소 연결 — P1
`POST /api/projects/{projectId}/integrations/github`

```json
{ "repositoryUrl": "https://github.com/team02/devflow" }
```
**응답 data**
```json
{ "fullName": "team02/devflow", "url": "https://github.com/team02/devflow" }
```

- 주소 형식: `https://github.com/{owner}/{repo}` (끝의 `.git`, `/` 허용). 형식 오류 → 400 `INVALID_REPOSITORY_URL`
- 저장소가 없거나 접근할 수 없음 → 400 `REPOSITORY_NOT_ACCESSIBLE` (연결 시 GitHub API로 한 번 확인)
- 이미 연결되어 있으면 **덮어쓰기**(CI/CD 화면에서 다시 연결 가능)
- 접근 토큰은 입력받지 않고 서버 공용 토큰(`GITHUB_TOKEN`, Secret)을 사용 ([8장](#8-결정이-필요한-항목) 확정 필요)
- 저장: [ERD](ERD) 4.1 `project_integrations` (provider=`GITHUB`)
- 프로젝트 만들기 모달은 프로젝트 생성 직후 이 API를 이어서 호출합니다.

### G2. GitHub 저장소 조회 — P1
`GET /api/projects/{projectId}/github/repository` → `{ "fullName", "url" }` 또는 `null`(미연결)

### G3. GitHub 이슈 목록 — P1
`GET /api/projects/{projectId}/github/issues`

**응답 data** (배열)
```json
[
  { "id": 51, "number": 51, "title": "프로젝트 생성 시 저장소 연결", "url": "https://github.com/team02/devflow/issues/51", "imported": true }
]
```

| 필드 | 설명 |
|------|------|
| id | **GitHub 이슈 번호와 같은 값** (G4 경로의 `{issueId}`로 사용) |
| number | GitHub 이슈 번호 |
| imported | 이 프로젝트에서 이미 업무로 가져온 이슈면 `true` |

- 열린 이슈(`state=open`)만, PR은 제외(GitHub Issues API는 PR도 이슈로 돌려주므로 `pull_request` 필드가 있는 항목은 거름)
- 최근 생성순 최대 100건

### G4. 이슈 → 업무 변환 — P1
`POST /api/projects/{projectId}/github/issues/{issueId}/tasks` (요청 body 없음, `{issueId}` = 이슈 번호)

- 이슈 제목으로 업무를 만들고(`TODO`, 담당자 없음), 본문은 `description`(1000자 초과 시 자름)
- `external_task_links`에 이슈 번호·URL 저장 → 응답 업무 객체의 `issue`에 포함
- 이미 가져온 이슈 → 409 `DUPLICATE_TASK_LINK`, 이슈 없음 → 404 `ISSUE_NOT_FOUND`
- Frontend는 여러 이슈를 선택하면 이 API를 하나씩 호출합니다.

### L1, L2. GitLab 연결 — P1
`POST /api/projects/{projectId}/integrations/gitlab`, `GET` 같은 경로

```json
{ "projectPath": "devflow/backend" }
```
**응답 data**: `{ "projectPath": "devflow/backend" }` (조회는 미연결 시 `null`)

- 경로 형식: `group/project` (하위 그룹 허용). 형식 오류 → 400 `INVALID_GITLAB_PATH`
- 연결 시 GitLab API(`GET /projects/:url-encoded-path`)로 존재를 확인하고 GitLab 프로젝트 ID를 함께 저장
- 저장: `project_integrations` (provider=`GITLAB`)
- ⚠️ 3차 CI/CD 도구가 GitHub Actions로 정해지면 L1·L2는 쓰지 않고, C1·D1이 연결된 GitHub 저장소의 Actions를 조회합니다. **C1·D1 응답 형식은 같게 유지**합니다.

### C1. 파이프라인 목록 — P1
`GET /api/projects/{projectId}/cicd/pipelines?page=0&size=10`

**응답 data**
```json
{
  "pipelines": [
    {
      "id": 318,
      "number": 318,
      "status": "RUNNING",
      "branch": "feature/task-search",
      "commitSha": "a41e9d7c12",
      "commitMessage": "작업 검색과 필터 추가",
      "startedAt": "2026-10-14T12:54:00+09:00",
      "finishedAt": null,
      "stages": [
        { "name": "BUILD", "status": "SUCCESS", "startedAt": "...", "finishedAt": "..." },
        { "name": "TEST", "status": "SUCCESS", "startedAt": "...", "finishedAt": "..." },
        { "name": "IMAGE", "status": "SUCCESS", "startedAt": "...", "finishedAt": "..." },
        { "name": "VERIFY", "status": "SUCCESS", "startedAt": "...", "finishedAt": "..." },
        { "name": "DEPLOY", "status": "RUNNING", "startedAt": "...", "finishedAt": null }
      ]
    }
  ],
  "totalCount": 120,
  "collectedAt": "2026-10-14T13:00:05+09:00"
}
```

| 필드 | 값 |
|------|----|
| status, stages[].status | `RUNNING` / `SUCCESS` / `FAILED` / `PENDING` ([6.1](#61-gitlab-파이프라인--status) 변환 규칙) |
| stages[].name | `BUILD` / `TEST` / `IMAGE` / `VERIFY` / `DEPLOY` (`.gitlab-ci.yml`의 stage `build`, `test`, `image`, `verify`, `deploy`를 대문자로) |
| commitMessage | 커밋 제목 한 줄. 못 가져오면 `null` |

- CI/CD 화면은 `size=1`로 "현재 상태"를, `size=10`으로 이력을 호출합니다. 단계(`stages`)는 목록 응답에 포함합니다(상세 C2 호출 없음).
- 출처: GitLab `GET /projects/:id/pipelines` + `GET /projects/:id/pipelines/:pid/jobs`(단계 상태). 15초 캐시.

### D1. 배포 이력 — P1
`GET /api/projects/{projectId}/deployments?page=0&size=10` (대시보드는 `size=3`, 현재 배포는 `size=1`)

**응답 data**
```json
{
  "deployments": [
    {
      "id": 3,
      "revision": 14,
      "imageTag": "v0.9.3-7f3c2a1",
      "commitSha": "7f3c2a1d9e",
      "environment": "production",
      "status": "SUCCESS",
      "deployedAt": "2026-10-14T12:48:00+09:00"
    }
  ],
  "totalCount": 14,
  "collectedAt": "2026-10-14T13:00:05+09:00"
}
```

| 필드 | 값 |
|------|----|
| status | `SUCCESS` / `FAILED` / `IN_PROGRESS` |
| environment | 배포 환경 이름 (`dev` = 온프레미스, `production` = AWS) |
| revision | Kubernetes Deployment 리비전 |

- 출처(1안, 권장): 파이프라인의 `deploy` 단계 결과 = 배포 1건. 이미지 태그는 커밋 SHA(`$CI_COMMIT_SHORT_SHA`).
- 출처(2안): Kubernetes ReplicaSet 이력(`deployment.kubernetes.io/revision`). 3차는 클러스터가 바뀌므로(온프렘 → AWS) 1안을 기본으로 합니다.

### K1. Kubernetes Deployment 상태 — P1
`GET /api/projects/{projectId}/k8s/deployments`

```json
{
  "deployments": [
    { "name": "backend", "desiredReplicas": 2, "availableReplicas": 2, "readyReplicas": 2, "updatedReplicas": 2 },
    { "name": "frontend", "desiredReplicas": 2, "availableReplicas": 2, "readyReplicas": 2, "updatedReplicas": 2 }
  ],
  "collectedAt": "2026-10-14T13:00:05+09:00"
}
```

### K2. Pod 목록 — P1
`GET /api/projects/{projectId}/k8s/pods`

```json
{
  "pods": [
    { "name": "backend-7d9f-x2k8p", "status": "Running", "readyContainers": 1, "totalContainers": 1, "restartCount": 3, "createdAt": "2026-10-14T12:48:00+09:00", "image": "backend:7f3c2a1" }
  ],
  "collectedAt": "2026-10-14T13:00:05+09:00"
}
```

- `status`: Pod phase(`Running`, `Pending`, `Succeeded`, `Failed`, `Unknown`). 컨테이너가 `CrashLoopBackOff` 등으로 대기 중이면 그 사유를 그대로 표시
- `restartCount`: 컨테이너 재시작 횟수 합계, `image`: 첫 번째 컨테이너 이미지의 `이름:태그`(레지스트리 경로 제외)
- K1·K2 공통: 네임스페이스는 환경변수 `K8S_NAMESPACE`(기본 `devflow`). Backend Pod의 ServiceAccount에 **해당 네임스페이스의 `pods`, `deployments` 조회(`get`, `list`) 권한만** 부여합니다. 10초 캐시.
- 구현: Fabric8 또는 공식 Kubernetes Java Client (클러스터 안에서는 ServiceAccount 토큰으로 자동 인증)

### O1. 모니터링 요약·추이 — P1
`GET /api/projects/{projectId}/monitoring/summary?range=1h` (`range`: `1h` / `6h` / `24h`, 기본 `1h`)

```json
{
  "httpRequestCount": 18420,
  "errorRate": 0.6,
  "avgResponseTimeMs": 1500,
  "cpuUsage": 55,
  "memoryUsage": 74,
  "replicas": { "ready": 2, "desired": 2 },
  "series": [
    { "timestamp": "2026-10-14T12:00:00+09:00", "errorRate": 0.4, "responseTimeMs": 380, "cpuUsage": 42, "memoryUsage": 69 }
  ],
  "collectedAt": "2026-10-14T13:00:05+09:00"
}
```

| 필드 | 단위 | 의미 |
|------|------|------|
| httpRequestCount | 건 | `range` 동안 요청 수 |
| errorRate | **%** (0~100) | 5xx 응답 비율 |
| avgResponseTimeMs | ms | 평균 응답 시간 |
| cpuUsage, memoryUsage | **%** (0~100) | Backend Pod 평균 |
| replicas | 개 | Backend Deployment 준비·목표 레플리카 |
| series | 12개 점 | `range`를 12구간으로 나눈 추이 (`1h`=5분, `6h`=30분, `24h`=2시간 간격) |

- 계산식은 [6.3](#63-prometheus--모니터링-지표) 참고. Prometheus `query`(현재 값), `query_range`(추이) 사용. 30초 캐시.

### I1~I3. 장애 — P1
| API | 요청 | 응답 data |
|-----|------|-----------|
| I1 `GET .../incidents` | — | 장애 배열 (발생 최신순, `RESOLVED`는 최근 24시간만) |
| I2 `PATCH .../incidents/{incidentId}/ack` | 없음 | 장애 객체 |
| I3 `PATCH .../incidents/{incidentId}/assignee` | `{ "assigneeId": 3 }` (팀원 `userId`) | 장애 객체 |

**장애 객체**
```json
{
  "id": 1,
  "title": "api 응답 시간이 기준(1.0초)을 넘고 있습니다.",
  "status": "OPEN",
  "severity": "WARNING",
  "occurredAt": "2026-10-14T12:48:00+09:00",
  "source": "Alertmanager",
  "assigneeId": null
}
```

- `status`: `OPEN` → `ACKNOWLEDGED` → `RESOLVED`, `severity`: `CRITICAL` / `WARNING` / `INFO`
- 담당자 이름은 Frontend가 팀원 목록(M2)으로 찾습니다.
- 오류: `OPEN`이 아닌 장애 확인 → 409 `INVALID_INCIDENT_STATUS`, 팀원이 아닌 담당자 → 400 `INVALID_INCIDENT_ASSIGNEE`, 없음 → 404 `INCIDENT_NOT_FOUND`

### I5. Alertmanager Webhook — P1 (Backend 전용)
`POST /api/webhooks/alertmanager` — Alertmanager의 webhook receiver가 호출 (클러스터 내부 전용)

- 인증: JWT 대신 공유 토큰 헤더(`Authorization: Bearer ${ALERTMANAGER_WEBHOOK_TOKEN}`) 확인, Ingress로 외부에 노출하지 않음
- 알림마다 `fingerprint`로 장애를 찾거나 새로 만듦. `status=firing` → `OPEN`, `status=resolved` → `RESOLVED`
- `title` = `annotations.summary`(없으면 `alertname`), `severity` = `labels.severity`, 프로젝트 = `labels.devflow_project_id`(Prometheus 알림 규칙에 라벨 추가)
- **완료 조건**: 테스트 알림을 보내면 모니터링 화면 장애 목록과 대시보드 배너에 표시

### G5. GitHub Webhook — P2 (Backend 전용)
`POST /api/webhooks/github` — 이슈·PR 상태 자동 반영

| 항목 | 내용 |
|------|------|
| 검증 | `X-Hub-Signature-256` HMAC (`GITHUB_WEBHOOK_SECRET`), 실패 401 |
| 중복 | `X-GitHub-Delivery` 저장 후 같은 값 무시 ([ERD](ERD) 4.4) |
| `pull_request` | PR 본문·브랜치에 `#이슈번호`가 있으면 연결된 업무에 PR 링크 저장, 상태 갱신. Merge 시 업무 `DONE` |
| `push` | 브랜치명·커밋 메시지에 `#이슈번호`가 있고 업무가 `TODO`면 `IN_PROGRESS` |
| `issues` | 이슈가 닫히면 링크 상태만 갱신(업무 상태는 바꾸지 않음) |
| 응답 | 빠르게 `202 Accepted` |

---

## 5. 신규 API — 화면 없음 (#147 계획, P2)

화면은 아직 없지만 기본 CRUD로 필요해 Issue #147에서 계획한 API입니다. 화면이 정해지면 Frontend가 연결합니다.

| # | API | 요청 | 규칙 |
|---|-----|------|------|
| P4 | `PATCH /api/projects/{projectId}` | `{ "name"?, "description"? }` | OWNER, 응답은 P3과 같음 |
| P5 | `DELETE /api/projects/{projectId}` | — | OWNER. 업무 → 장애 → 연동 → 팀원 → 프로젝트 순으로 한 트랜잭션에서 삭제 ([ERD](ERD) 3장) |
| M3 | `DELETE /api/projects/{projectId}/members/{memberId}` | — | OWNER. OWNER 본인 제거 불가(400 `CANNOT_REMOVE_OWNER`). 담당 업무·장애의 담당자를 `null`로 |
| M4 | `PATCH /api/projects/{projectId}/members/{memberId}/role` | `{ "role": "OWNER" \| "MEMBER" }` | OWNER. 소유권 이전 시 `projects.owner_id`도 변경 |
| T7 | `DELETE /api/projects/{projectId}/tasks/{taskId}` | — | OWNER 또는 담당자(확정 필요). 이슈 링크도 삭제 |
| A6 | `PATCH /api/users/me` | `{ "name" }` | 1~50자 |
| L3 | `DELETE /api/projects/{projectId}/integrations/gitlab` | — | OWNER |

- 삭제 API 응답: `200` + `data: null` (기존 `ApiResponse` 형식 유지)

---

## 6. 외부 데이터 변환 규칙

### 6.1 GitLab 파이프라인 → `status`
| GitLab | DevFlow |
|--------|---------|
| `running` | `RUNNING` |
| `success` | `SUCCESS` |
| `failed`, `canceled` | `FAILED` |
| `created`, `pending`, `waiting_for_resource`, `preparing`, `scheduled`, `manual`, `skipped` | `PENDING` |

### 6.2 GitHub PR → `pullRequest.status`
| GitHub | DevFlow |
|--------|---------|
| `merged == true` | `MERGED` |
| `state == open` 이고 리뷰 요청자가 있거나 리뷰가 1건 이상 | `IN_REVIEW` |
| `state == open` (그 외) | `OPEN` |
| 머지 없이 닫힘 | 링크 유지, `pullRequest: null`로 응답 |

### 6.3 Prometheus → 모니터링 지표
2차 Grafana 대시보드(`monitoring/grafana/dashboards/devflow-eks-monitoring.json`)가 쓰는 지표와 같은 지표를 사용합니다. Spring Boot Actuator가 `http_server_requests_seconds_*`, `process_cpu_usage`, `jvm_memory_*`를 내보내고, kube-state-metrics가 `kube_*`를 내보냅니다.

| 필드 | PromQL (`job="backend"`, `[w]` = 구간 길이) |
|------|---------------------------------------------|
| httpRequestCount | `sum(increase(http_server_requests_seconds_count{job="backend"}[range]))` |
| errorRate | `100 * sum(rate(http_server_requests_seconds_count{job="backend",status=~"5.."}[w])) / sum(rate(http_server_requests_seconds_count{job="backend"}[w]))` |
| avgResponseTimeMs | `1000 * sum(rate(http_server_requests_seconds_sum{job="backend"}[w])) / sum(rate(http_server_requests_seconds_count{job="backend"}[w]))` |
| cpuUsage | `100 * avg(process_cpu_usage{job="backend"})` |
| memoryUsage | `100 * sum by (pod)(jvm_memory_used_bytes{job="backend",area="heap"}) / sum by (pod)(jvm_memory_max_bytes{job="backend",area="heap"})`의 평균 |
| replicas | `kube_deployment_status_replicas_available{namespace="devflow",deployment="backend"}`, `kube_deployment_spec_replicas{...}` |

- 요청이 0건인 구간은 `errorRate`, `avgResponseTimeMs`를 `0`으로 보냅니다(NaN 금지).
- Prometheus 주소는 환경변수 `PROMETHEUS_URL` (2차: `http://prometheus.monitoring.svc:9090` 형태)

---

## 7. Frontend 변경 요청

| # | 항목 | 현재 Frontend | 요청 | 이유 |
|---|------|---------------|------|------|
| 1 | 업무 목록 응답 (T1) | `data`를 `Task[]`로 받음 (`api/taskApi.ts` 주석: "페이지 정보 포함 여부는 Backend 확인 전") | `{ tasks: Task[], totalCount }`로 받기 | 파이프라인·배포 목록과 형식을 통일하고, 페이지 이동에 전체 건수 사용. 2차 화면(`useProjectDetailData`)도 같이 수정 |

그 외 경로, 필드명, 상태 값은 모두 Frontend 코드를 그대로 따릅니다.

---

## 8. 결정이 필요한 항목

| # | 항목 | 제안 | 결정 |
|---|------|------|------|
| 1 | GitHub·GitLab 연결 시 접근 토큰 입력 | 입력받지 않음. 서버 공용 토큰(Secret) 사용 | |
| 2 | 업무 삭제 MEMBER 권한 | 담당자 본인만 허용 | |
| 3 | 연동 등록·해제 권한 | OWNER만 | |
| 4 | 장애 확인·담당자 지정 권한 | 팀원 전체 | |
| 5 | 3차 CI/CD 도구 | (팀 결정) — GitHub Actions면 C1·D1 출처만 바뀌고 응답 형식은 동일 | |
| 6 | 장애 수집 대상 | Alertmanager Webhook (I5) | |
| 7 | 업무 목록 응답 형식 변경 (7장) | `{ tasks, totalCount }` | |

---

## 9. 공통 개선 (🛠, M2)

| # | 내용 | 이유 |
|---|------|------|
| 1 | 인증 실패를 `401` + JSON(`INVALID_TOKEN`)으로 응답 | 지금은 본문 없는 403이라 Frontend가 `/users/me`에서만 만료를 판단함 |
| 2 | 잘못된 JSON, 잘못된 enum·path 값을 `400`으로 응답 | 지금은 500 |
| 3 | 오류 코드 정리: 담당자 오류 통일(`INVALID_TASK_ASSIGNEE`), 프로젝트 없음 `PROJECT_NOT_FOUND`, 회원가입 `name` 길이 검증 | [API Specification](API-Specification) 10.1 |
| 4 | 외부 연동 계층: `GithubClient`, `GitlabClient`, `KubernetesClient`, `PrometheusClient`를 분리하고 타임아웃(3초)·캐시·오류 변환(502/504)을 공통 처리 | 외부 장애가 다른 화면으로 번지지 않게 |
| 5 | 새 환경 변수: `GITHUB_TOKEN`, `GITHUB_WEBHOOK_SECRET`, `GITLAB_URL`, `GITLAB_TOKEN`, `PROMETHEUS_URL`, `K8S_NAMESPACE`, `ALERTMANAGER_WEBHOOK_TOKEN` | 모두 Secret 또는 ConfigMap으로 주입, 저장소에 값 커밋 금지 |

---

## 10. 구현 순서 (마일스톤 기준)

| 시점 | 묶음 | API | 완료 기준 |
|------|------|-----|-----------|
| M2 (~10/16) | 컨테이너 대응 + 공통 개선 | 9장 #1~#3, CORS, graceful shutdown | develop 머지, CI 통과 |
| M3 (~10/23) | **P0: 화면이 실제 데이터로 동작** | P1~P3 `role`, T1 검색·페이지, T2·T3 이슈·PR 필드, T4 업무 수정 + Flyway V1·V2 | 목 모드 없이 작업 보드·대시보드(내 작업) 동작, Postman 테스트 추가 |
| M3~M4 | **P1-a: GitHub·GitLab 연동** | G1~G4, L1·L2, C1, D1 + Flyway V3 | 프로젝트 만들기에서 연결 → CI/CD 화면에 실제 파이프라인·배포 이력 표시 |
| M4 (~10/30) | **P1-b: 운영 상태** | K1, K2, O1, I1~I3, I5 + Flyway V4 | 모니터링 화면이 실제 클러스터·Prometheus 데이터 표시, 테스트 알림이 장애로 등록 |
| M5 (~11/06) | P2 | G5 Webhook, 5장 API | PR Merge 시 업무 자동 `DONE` |
| 여유 시 | P3 | A4·A5, G6~G8, C2, D2, I4, X1 | — |

- M3~M4는 클러스터가 온프레미스(kubeadm)에서 AWS로 바뀌는 시기이므로, K8s·Prometheus 주소는 모두 환경변수로 받아 **환경이 바뀌어도 코드 변경 없이** 동작하게 합니다.
- 각 묶음은 GitHub Issue로 등록하고 `role/backend`, `area/backend` 라벨과 해당 마일스톤을 붙입니다.

---

## 변경 이력

| 날짜 | 내용 | 작성 |
|------|------|------|
| 2026-10-14 | 최초 작성: Frontend 3차 구현(PR #13) 호출 코드·타입·목 응답을 기준으로 Backend 구현 API 전체 정리 | @alberione1110 |
