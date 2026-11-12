# Backend API 구현 목록

DevFlow는 프로젝트·업무 관리와 **GitHub 개발 활동 → CI/CD → 배포 → Kubernetes 운영 → 모니터링·장애**를 한 화면에서 이어 보는 DevOps 통합 프로젝트 관리 시스템을 목표로 합니다. 이 페이지는 그 목표를 위해 **Backend가 구현해야 하는 API 전체**와, 각 API가 Frontend와 맞춰야 하는 요청·응답 형식을 정리한 구현 기준 문서입니다.

| 항목 | 내용 |
|------|------|
| 기준 코드 | `develop` `f6966da` (Backend 2차 구현 + Frontend 3차 화면, PR #13) |
| 근거 자료 | Frontend 호출 코드 `frontend/src/api/*.ts`, 응답 타입 `frontend/src/types/*.ts`, 목 응답 `frontend/src/mocks/*.ts` · 화면설계서 `docs/frontend/Frontend_Design_Phase3.md` (3차 Issue #5, #12) · 2차 레포 Issue #147 `[DOCS] 3차 기획 논의` · Wiki [API Specification](API-Specification), [ERD](ERD) · **화면 시안 6장**(로그인, 대시보드, CI/CD, 프로젝트 만들기, 작업 보드, 모니터링 — 2026-10-14 공유) |
| 작성 | @alberione1110 (2026-10-14 최초, 2026-11-12 최종 갱신) |
| 최종 상태 | `develop` `f9e5be2` 기준 API **50개 구현 완료**, Flyway V1~V8, 단위 테스트 104개 + Compose 통합 테스트 22단계. 아래 "구현 현황" 표가 최종 상태이고, 1~13장의 설계 메모는 결정 과정 기록으로 남겨 둡니다 |

> **원칙: Frontend가 이미 구현한 형식을 계약으로 삼습니다.**
> Frontend 화면 6종이 목 데이터로 완성되어 있으므로, 경로·필드명·상태 값은 Frontend 코드에 맞추고 Backend가 그 형식으로 응답합니다. Frontend 변경이 필요한 곳은 [7장](#7-frontend-변경-요청)에 따로 적었습니다.
> 화면 시안에는 있지만 현재 Frontend 코드에는 아직 없는 값(소셜 로그인, 장애 상세 수치, 배포 커밋 메시지 등)은 [11장](#11-화면-시안-대조-결과)에서 찾아 API에 추가했습니다. 추가 필드는 모두 **선택 필드**라 기존 Frontend 코드는 그대로 동작합니다.
> [API Specification](API-Specification)의 3차 설계안(6.2 추가 필드, 8장) 중 이 문서와 다른 부분은 **이 문서가 우선**합니다.

---

## 구현 현황 (최종, 2026-11-12)

| 묶음 | API | 상태 |
|------|-----|------|
| M2 공통 | 401/403 JSON, 400/405/500, CORS, graceful shutdown | ✅ PR #15 |
| BE-A | P1~P3 `role`, T1 검색·필터·정렬·페이지, T2·T3 이슈·PR 필드(null), T4 업무 수정, Flyway V1·V2 | ✅ PR #19 |
| BE-B | D1 배포 이력, D3 배포 기록 Webhook, I1~I3·I6·I7 장애, I5 Alertmanager, 자동 해결, Flyway V3·V4 | ✅ PR #23 |
| BE-C | K1·K2, O1, E1~E3, C1 파이프라인(GitHub Actions), G1·G2 저장소 연결, L2(항상 null), D1 `health`, 외부 조회 캐시, Flyway V5 | ✅ PR #24 |
| BE-D | X1~X3 소셜 로그인 (GitHub·Google, 1회용 code 교환), Flyway V6 | ✅ PR #27 |
| BE-E | E4 DB, E5 로드밸런서 (AWS는 AssumeRole 읽기 전용, 온프렘은 Prometheus) | ✅ PR #28 |
| BE-F | **프로젝트별 클라우드 연결** CL1~CL5, Webhook 토큰 WT1·WT2, 운영 상태 API를 프로젝트 환경 기준으로 변경 ([14장](#14-프로젝트별-클라우드-연결-확정안-2026-10-17)), Flyway V7 | ✅ PR #31 |
| T6·T7 | 담당자 해제(`assigneeId: null`), 업무 삭제 | ✅ PR #33 |
| 캐시 안정화 | Redis 실패 시 30초간 메모리 캐시로 우회, 경고 로그 1회 (모니터링 요약 10.3초 → 약 1초) | ✅ PR #44 #47 |
| BE-G | **업무 첨부파일** A1~A4 ([15장](#15-업무-첨부파일-a1a4-2026-10-27)), Flyway V8 / A5 스트리밍 다운로드·저장 실패 시 정리·`memory` 저장소(@KimMinHo-02) | ✅ PR #62 / #78 |
| BE-H | p95용 히스토그램, D3 `pipelineId` 없는 재전송 중복 방지, 종료 중 Pod `Terminating` 표시 | ✅ PR #64 |
| 품질 | Spring Boot 3.5.16 (Trivy CRITICAL 10 → 6), k6 스크립트 4종 + CI smoke, 배포 후 API 점검 스크립트 | ✅ PR #56 #65 / `scripts/aws-api-check.mjs` |
| C1 개선 | 파이프라인 단계를 **Step 실행 결과 단위**로 배정 (실행 안 된 배포가 성공으로 보이던 문제, [16장](#16-c1-파이프라인-단계-배정-규칙-최종-2026-11-05)) | ✅ PR #88 |

**구현하지 않은 항목**: 프로젝트 수정·삭제, 팀원 제거·역할 변경, 프로필 수정, 토큰 갱신·로그아웃, GitHub 이슈·PR 연동(G3~G5), GitLab 연결(L1, L2는 항상 `null`), 비용 조회(E6). 이유는 아래 범위 결정 표를 참고합니다.

**범위 결정 (2026-10-14~15)**

| 결정 | 이유 |
|------|------|
| ⛔ E6 비용 조회 제외 | Cost Explorer 최대 24시간 지연(현재 상태 화면과 맞지 않음), 호출당 요금, 프로젝트별 분리에 전 리소스 태깅 선행 필요, `ce:*` 권한이 최소 권한과 충돌 → 발표에서 Cost Explorer·태깅 전략으로 설명 |
| ⛔ G3~G5 이슈·PR 연동 제외 | 3차 차별점(배포·운영 상태)과 거리, Webhook 서명·동기화 등 보안·구현 부담, 일정. 업무의 `issue`·`pullRequest`는 `null`로 형식만 유지 |
| ✅ G1·G2 저장소 연결은 최소 구현 | C1이 GitHub Actions를 조회하려면 저장소가 필요. `owner/repo`만 저장, 토큰은 서버 공용 `GITHUB_TOKEN` |
| ✅ C1 = GitHub Actions, L1 없음 | 3차 M3 CI 기준. BUILD·TEST·IMAGE·VERIFY·DEPLOY 5단계로 배정(최종 규칙은 [16장](#16-c1-파이프라인-단계-배정-규칙-최종-2026-11-05): Step 단위). L2는 화면이 깨지지 않게 항상 `null` |
| ✅ K1·K2·E2·E3는 Prometheus 경유 | Kubernetes API 대신 kube-state-metrics·node-exporter 지표 조회 → Backend에 클러스터 조회 권한(ServiceAccount Role) 불필요, 환경마다 Prometheus 주소 하나로 처리. 스크레이프 주기(약 30초)만큼 늦을 수 있어 `collectedAt`으로 표시 |
| ✅ 장애에 `environment` 추가 | E1 환경별 열린 장애 수·health 판정 |

## 0. 요약

| 구분 | 개수 | 내용 |
|------|------|------|
| ✅ 구현 완료, 그대로 사용 | 8 | 회원가입, 로그인, 내 정보, 팀원 등록·목록, 업무 상태·담당자 변경(응답 업무 객체에 이슈·PR 필드만 추가), 헬스체크 |
| 🔧 구현됨, 변경 필요 | 6 | 프로젝트 생성·목록·상세(`role` 추가), 업무 목록(검색·필터·페이지 + 응답 형식), 업무 생성·상세(이슈·PR 필드) |
| 🆕 신규, Frontend가 호출 | 16 | 업무 수정, GitHub 연동 4, GitLab 연동 2, 파이프라인, 배포, K8s 2, 모니터링, 장애 4(I7 전체 장애 포함) |
| 🆕 신규, Backend 전용 | 3 | GitHub Webhook, Alertmanager Webhook, 배포 기록 Webhook(CI → DevFlow) |
| 🆕 신규, 시안 대조로 추가 | 4 | GitHub 로그인, Google 로그인, 소셜 로그인 토큰 교환, 장애 해결 처리 |
| 💡 제안, 화면 미정 | 6 | 환경 요약, 노드, HPA, DB, 로드밸런서, 비용 ([12장](#12-클라우드환경-상태-api-제안)) |
| 🆕 신규, 화면 없음 (#147 계획) | 7 | 프로젝트 수정·삭제, 팀원 제거·역할 변경, 업무 삭제, 프로필 수정, GitLab 연결 해제 |
| ⏸ 후순위 | 8 | 토큰 갱신·로그아웃, PR·커밋·브랜치 조회, 파이프라인·배포·장애 상세 |
| 🛠 공통 개선 | 5 | 401 인증 응답, 400 입력 오류 처리, 오류 코드 정리, 외부 연동 계층, 시간 형식 ([9장](#9-공통-개선--m2)) |
| 🧩 API 외 개발 | 23 + DB 7단계 | 구조, 외부 연동·수집, 알림 규칙, 보안·권한, 소셜 로그인, DB 마이그레이션, 테스트 ([13장](#13-backend-추가-개발-항목-api-외)) |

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
| T6 | 담당자 변경 | PATCH | `/api/projects/{projectId}/tasks/{taskId}/assignee` | 업무 수정 모달 (`{"assigneeId": null}`이면 담당자 해제, 10/18) | — | ✅ |
| T7 | 업무 삭제 | DELETE | `/api/projects/{projectId}/tasks/{taskId}` | 업무 수정 모달 (OWNER·담당자에게만 버튼) | P2 | ✅ 10/18 |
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
| I6 | 장애 해결 처리 | PATCH | `/api/projects/{projectId}/incidents/{incidentId}/resolve` | 모니터링 화면 (버튼 추가 필요) | P2 | 🆕 시안 |
| I7 | 내 전체 프로젝트 장애 | GET | `/api/users/me/incidents` | 사이드바 "전체 장애" 배지, 전체 장애 화면(`/incidents`) | P1 | 🆕 FE 요청 |
| D3 | 배포 기록 Webhook | POST | `/api/webhooks/deployments` | — (CI 배포 단계가 호출) | P1 | 🆕 |
| X1 | GitHub로 계속하기 | GET | `/oauth2/authorization/github` | 로그인 화면 (시안) | P2 | 🆕 시안 |
| X2 | Google로 계속하기 | GET | `/oauth2/authorization/google` | 로그인 화면 (시안) | P2 | 🆕 시안 |
| X3 | 소셜 로그인 토큰 교환 | POST | `/api/auth/oauth/token` | 로그인 콜백 화면 (시안) | P2 | 🆕 시안 |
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
  "totalCount": 24,
  "statusCounts": { "TODO": 6, "IN_PROGRESS": 5, "DONE": 13 }
}
```

- `statusCounts`: 시안의 칸 제목 "할 일 6 / 진행 중 5 / 완료 13"과 "전체 24개"용. **`status` 필터를 뺀 나머지 조건**(keyword, assigneeId)으로 센 상태별 건수입니다. 상태 칩으로 하나를 골라도 세 상태 건수가 모두 나옵니다. 한 번의 `GROUP BY status` 쿼리로 구하므로 Frontend가 상태별로 3번 호출하지 않아도 됩니다.
- `totalCount`: `status`까지 포함한 **모든 조건**의 전체 건수(페이지 이동용). `page`는 0부터 시작(Spring Pageable 기본) — Frontend 확인 2026-10-14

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
| commitMessage | 커밋 제목 한 줄. **포함함**(확정 2026-10-14). GitLab 파이프라인 API에는 커밋 메시지가 없어 커밋 조회(`GET /projects/:id/repository/commits/:sha`)를 추가로 하고 SHA별로 캐시합니다. 못 가져오면 `null` → Frontend는 SHA만 표시 |

- CI/CD 화면은 `size=1`로 "현재 상태"를, `size=10`으로 이력을 호출합니다. 단계(`stages`)는 **목록의 모든 파이프라인에 항상** 포함합니다(상세 C2 호출 없음). 시안 이력의 "실패 (Test)"는 `stages`에서 처음 실패한 단계로 표시합니다.
- 시안의 "소요 시간 5분 02초", 단계별 "1분 12초"는 `startedAt`·`finishedAt` 차이로 Frontend가 계산합니다.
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
      "deployedAt": "2026-10-14T12:48:00+09:00",
      "commitMessage": "로그인 만료 처리 추가",
      "health": "HEALTHY"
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
| commitMessage | 커밋 제목 한 줄 (시안 "7f3c2a1 로그인 만료 처리 추가"). 없으면 `null` |
| health | **가장 최근 배포에만** 채움: `HEALTHY`(레플리카 모두 준비, 시안 "정상 실행 중") / `DEGRADED`(일부만 준비) / `DOWN`(준비 0). 이전 배포는 `null`. K1과 같은 Kubernetes 조회 결과로 계산 |

- 출처: **CI 배포 단계가 D3 Webhook으로 배포 결과를 보내고, Backend가 `deployments` 테이블에 저장**합니다([ERD](ERD) 4.5). 온프레미스·AWS 어느 클러스터에 배포해도, GitLab·GitHub Actions 어느 도구를 써도 같은 방식으로 이력이 쌓입니다.
- 파이프라인 `deploy` 단계 조회나 ReplicaSet 이력만으로는 커밋 메시지·리비전·환경을 한 번에 얻기 어려워 쓰지 않습니다.

### D3. 배포 기록 Webhook — P1 (Backend 전용)
`POST /api/webhooks/deployments` — CI 파이프라인 배포 단계의 마지막(`scripts/deploy.sh`, `health-check.sh` 뒤)에 호출

> **2026-10-17**: 프로젝트별 배포 토큰(14.3 WT2)을 쓰면 `projectId`는 생략 가능(넣으면 토큰의 프로젝트와 같아야 함)

```json
{
  "projectId": 1,
  "environment": "production",
  "service": "backend",
  "commitSha": "7f3c2a1d9e",
  "commitMessage": "로그인 만료 처리 추가",
  "imageTag": "v0.9.3-7f3c2a1",
  "revision": 14,
  "status": "SUCCESS",
  "pipelineId": 317,
  "deployedAt": "2026-10-14T14:20:00+09:00"
}
```

- 인증: 공유 토큰 헤더(`Authorization: Bearer ${DEPLOY_WEBHOOK_TOKEN}`), CI 변수로 등록
- 배포 시작 시 `IN_PROGRESS`로 한 번, 끝나면 `SUCCESS`/`FAILED`로 한 번 보냅니다(같은 `pipelineId`+`service`면 갱신).
- `revision`은 배포 후 Deployment의 `deployment.kubernetes.io/revision` 주석에서 읽습니다.
- **완료 조건**: CI로 한 번 배포하면 CI/CD 화면 "현재 배포"와 대시보드 "최근 배포"에 표시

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
- K1·K2 공통: 네임스페이스는 환경변수 `K8S_NAMESPACE`(기본 `devflow`). 10초 캐시. 선택 파라미터 `env`(12.1).
- **구현(PR #24, 변경)**: Kubernetes API 대신 **Prometheus의 kube-state-metrics 지표**로 조회합니다. K1 = `kube_deployment_spec_replicas`, `kube_deployment_status_replicas_{available,ready,updated}` / K2 = `kube_pod_status_phase`, `kube_pod_container_{info,status_ready,status_restarts_total,status_waiting_reason}`, `kube_pod_created`. Backend ServiceAccount 조회 Role은 필요 없습니다.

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
| avgResponseTimeMs | ms | 평균 응답 시간 (요약 카드) |
| series[].responseTimeMs | ms | 구간별 응답 시간 (추이 차트). 요약은 `avgResponseTimeMs`, 추이는 `responseTimeMs`로 이름이 다름 — Frontend 타입과 같음 |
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
  "projectId": 1,
  "projectName": "DevFlow 서비스",
  "title": "api 응답 시간이 기준(1.0초)을 넘고 있습니다.",
  "status": "OPEN",
  "severity": "WARNING",
  "occurredAt": "2026-10-14T12:48:00+09:00",
  "source": "Alertmanager",
  "assigneeId": null,
  "summary": "p95 1.8초 (기준 1.0초)",
  "metric": { "name": "http_p95_response_time", "currentValue": 1.8, "threshold": 1.0, "unit": "s" },
  "firing": true,
  "acknowledgedAt": null,
  "resolvedAt": null
}
```

| 추가 필드 | 시안 위치 | 설명 |
|-----------|-----------|------|
| summary | 장애 제목 아래 "p95 1.8초 (기준 1.0초)" | 알림 규칙의 `annotations.description`. 없으면 `metric`으로 Backend가 만듦 |
| metric | 같은 줄의 수치, 대시보드 배너 "기준(1.0초)" | 알림 규칙의 현재 값·기준 값·단위. 지표가 없는 알림은 `null` |
| firing | 두 번째 장애 "현재 안정화됨" | Alertmanager가 아직 알림을 보내는 중이면 `true`, `resolved`를 보냈으면 `false` |
| acknowledgedAt, resolvedAt | — | 확인·해결 시각 |
| projectId, projectName | 전체 장애 화면의 프로젝트별 묶음 (I7) | I1~I3, I6, I7 응답 모두 포함 (FE 요청 2026-10-15) |

- "14:20부터 12분째"는 `occurredAt`으로, "확인함"은 `status=ACKNOWLEDGED`로, 대시보드 "주의가 필요한 항목이 1건"은 `status=OPEN` 개수로 Frontend가 만듭니다.
- **상태 규칙**: Alertmanager `firing` → 새 장애 `OPEN` / `resolved` → `firing=false`. 아무도 확인하지 않은 `OPEN`은 그대로 유지해 사람이 보게 하고, `ACKNOWLEDGED`는 30분 동안 다시 울리지 않으면 자동 `RESOLVED`. 사람이 I6으로 직접 해결 처리할 수도 있습니다.
- `status`: `OPEN` → `ACKNOWLEDGED` → `RESOLVED`, `severity`: `CRITICAL` / `WARNING` / `INFO`
- 담당자 이름은 Frontend가 팀원 목록(M2)으로 찾습니다.
- **I2 중복 확인 (확정 2026-10-15)**: 이미 `ACKNOWLEDGED`인 장애를 다시 확인하면 오류가 아니라 **200 + 현재 장애 객체**를 그대로 돌려줍니다(먼저 확인한 사람·시각 유지). 다른 팀원이 먼저 눌렀거나 화면이 오래 열려 있던 경우를 정상으로 처리하기 위함입니다.
- 오류: `RESOLVED` 장애 확인 → 409 `INVALID_INCIDENT_STATUS`, 팀원이 아닌 담당자 → 400 `INVALID_INCIDENT_ASSIGNEE`, 없음 → 404 `INCIDENT_NOT_FOUND`

### I5. Alertmanager Webhook — P1 (Backend 전용)
`POST /api/webhooks/alertmanager` — Alertmanager의 webhook receiver가 호출 (클러스터 내부 전용)

- 인증: JWT 대신 공유 토큰 헤더(`Authorization: Bearer ${ALERTMANAGER_WEBHOOK_TOKEN}`) 확인, Ingress로 외부에 노출하지 않음
- **2026-10-17**: 프로젝트별 Alertmanager 토큰(14.3 WT2) 사용 시 토큰으로 프로젝트를 정하므로 `devflow_project_id` 라벨 불필요
- 알림마다 `fingerprint`로 장애를 찾거나 새로 만듦. 상태 규칙은 I1~I3의 "상태 규칙" 참고
- `title` = `annotations.summary`(없으면 `alertname`), `summary` = `annotations.description`, `metric` = `annotations.current_value`·`threshold`·`unit`, `severity` = `labels.severity`, 프로젝트 = `labels.devflow_project_id` (알림 규칙 작성 기준은 [13장](#13-backend-추가-개발-항목-api-외) B-3)
- **완료 조건**: 테스트 알림을 보내면 모니터링 화면 장애 목록과 대시보드 배너에 표시

### I6. 장애 해결 처리 — P2
`PATCH /api/projects/{projectId}/incidents/{incidentId}/resolve` — 요청 body 없음, 응답은 장애 객체

- 용도: 자동 해결(아래)보다 **먼저 사람이 직접 닫는 경우**. `OPEN`, `ACKNOWLEDGED` 모두 해결할 수 있습니다.
- **`firing=true`(아직 알림이 울리는 중)여도 해결할 수 있습니다.** 다만 같은 알림이 계속 울리면 Alertmanager가 반복 전송(`repeat_interval`)할 때 **새 장애로 다시 열립니다**. Frontend는 `firing=true`일 때 "알림이 아직 울리는 중이에요. 해결해도 계속 울리면 다시 열립니다."처럼 확인 문구를 보여 줍니다.
- 이미 `RESOLVED`면 409 `INVALID_INCIDENT_STATUS`
- 버튼 표시(Frontend 확정 2026-10-14): `status`가 `RESOLVED`가 아닌 장애에 표시

### I7. 내 전체 프로젝트 장애 — P1 (FE 요청 2026-10-15)
`GET /api/users/me/incidents?status=OPEN,ACKNOWLEDGED`

```json
{
  "openCount": 3,
  "incidents": [
    { "id": 1, "projectId": 1, "projectName": "DevFlow 서비스", "title": "...", "status": "OPEN", "...": "I1 장애 객체와 동일" }
  ]
}
```

| 항목 | 규칙 |
|------|------|
| 범위 | 로그인한 사용자가 팀원(OWNER·MEMBER)인 프로젝트의 장애만. 프로젝트마다 권한을 따로 확인하지 않고 `project_members` 조인 한 번으로 조회 |
| `status` | 쉼표로 여러 값(`status=OPEN,ACKNOWLEDGED`). 반복 형식(`status=OPEN&status=ACKNOWLEDGED`)도 같은 결과. 생략하면 `OPEN,ACKNOWLEDGED`. 없는 값은 400 `INVALID_REQUEST` |
| `openCount` | `status` 조건과 상관없이 내 프로젝트 전체의 `OPEN` 건수 (사이드바 배지) |
| 정렬·개수 | 발생 최신순(I1과 동일), 최대 100건. `RESOLVED`를 지정하면 I1처럼 최근 24시간만 |
| 갱신 주기 | 1분 간격 호출 OK. 외부 시스템 호출 없이 DB만 조회하고 `incidents(project_id, status, occurred_at)` 인덱스 사용(Flyway V4). 탭이 안 보일 때(`document.hidden`)는 호출을 멈추는 것을 권장 |
| 읽기 전용 | 확인·담당자 지정·해결은 I2, I3, I6(프로젝트별)로만 |

**자동 해결 규칙 (확정 2026-10-14)**

| 상황 | 결과 |
|------|------|
| 알림이 풀림(`firing=false`) + `ACKNOWLEDGED` | 30분 동안 다시 울리지 않으면 자동 `RESOLVED` |
| 알림이 풀림(`firing=false`) + `OPEN` (아무도 확인 안 함) | **자동으로 닫지 않음**. 누군가 확인(I2)하면 그때부터 위 규칙 적용 |
| 해결 후 같은 알림이 다시 울림 | 새 장애(`OPEN`)로 생성 |

→ 해결 버튼은 "꼭 눌러야 하는 버튼"이 아니라 **빨리 닫고 싶을 때 쓰는 보조 버튼**입니다. 사람이 반드시 해야 하는 일은 "확인"입니다.

### X1~X3. 소셜 로그인 (GitHub, Google) — P2
시안 로그인 화면의 "GitHub로 계속하기", "Google로 계속하기" 버튼입니다. Spring Security OAuth2 Client를 사용합니다. 아래 규칙은 Frontend(@ssac-JW) 질문에 대한 답으로 **2026-10-14 확정**했습니다.

**흐름**

| 단계 | 흐름 |
|------|------|
| 1 | Frontend 버튼 → 브라우저를 `/oauth2/authorization/github` 또는 `/google`로 이동 (페이지 이동, axios 호출 아님) |
| 2 | 사용자가 GitHub·Google에서 동의 → `/login/oauth2/code/{provider}`로 돌아옴 (Spring Security가 처리) |
| 3-성공 | Backend가 사용자를 찾거나 만들고, **1회용 code**를 붙여 `{FRONTEND_BASE_URL}/oauth/callback?code=...`로 리다이렉트 |
| 3-실패 | `{FRONTEND_BASE_URL}/oauth/callback?error={오류 코드}`로 리다이렉트 (아래 표) |
| 4 | Frontend가 X3 `POST /api/auth/oauth/token` `{ "code": "..." }` → 기존 로그인과 같은 `{ accessToken, tokenType }` 응답 |

**콜백 실패 형식** — `?error=` 값은 아래 4개뿐이며, Frontend가 코드별 안내 문구를 보여 주고 로그인 화면으로 보냅니다(사용자 문구는 URL에 넣지 않음).

| error | 상황 | 안내 문구 예시 |
|-------|------|----------------|
| `access_denied` | 사용자가 GitHub·Google 화면에서 취소 | 로그인을 취소했어요. |
| `email_not_available` | 확인된 이메일을 가져올 수 없음 (GitHub 이메일 비공개 + 인증된 이메일 없음, Google 이메일 미인증) | GitHub 계정에 인증된 이메일이 없어요. 이메일로 로그인해 주세요. |
| `account_conflict` | 같은 이메일 계정에 **다른** GitHub·Google 계정이 이미 연결됨 | 이 이메일은 다른 소셜 계정에 연결되어 있어요. |
| `oauth_failed` | 그 밖의 오류 (제공자 장애, 상태값 불일치 등) | 로그인에 실패했어요. 다시 시도해 주세요. |

**같은 이메일 계정이 있을 때** — **자동으로 연결하고 그대로 로그인**합니다(오류 아님). 단, 제공자가 **인증된 이메일**이라고 확인해 준 경우에만 연결합니다(Google `email_verified`, GitHub `GET /user/emails`의 `verified`). 인증되지 않은 이메일은 `email_not_available`로 처리해 남의 계정에 연결되는 것을 막습니다.

**1회용 code**

| 항목 | 규칙 |
|------|------|
| 유효 시간 | **60초**, **1회만 사용** (교환 성공 즉시 폐기) |
| 저장 위치 | DB `oauth_login_codes` ([ERD](ERD) 4.6). Backend Pod가 여러 개(HPA)여도 어느 Pod에서든 교환되도록 메모리가 아닌 DB에 저장 |
| 만료·재사용 | X3가 400 `INVALID_OAUTH_CODE` + `message: "로그인 시간이 지났어요. 다시 로그인해 주세요."` |
| Frontend 권장 | 콜백 화면 진입 즉시 X3 호출, 호출 전에 `history.replaceState`로 URL에서 `code`를 지움 → 새로고침·뒤로 가기로 다시 들어오면 code가 없으므로 바로 로그인 화면으로 |

**Frontend 주소와 경로 (환경별)**

| 항목 | 내용 |
|------|------|
| 돌려보낼 Frontend 주소 | 환경 변수 `FRONTEND_BASE_URL` — 로컬 `http://localhost:3000`, 온프레미스 dev 주소, AWS prod 도메인 |
| OAuth 콜백 주소(redirect URI) | `{FRONTEND_BASE_URL}/login/oauth2/code/{github\|google}` — **Frontend 주소를 거쳐 Backend로 전달**되게 고정. 로그인 과정이 한 도메인 안에서 끝나 쿠키 문제가 없음 |
| Vite 개발 서버 프록시 | `/oauth2`, `/login/oauth2` 두 경로를 `localhost:8080`으로 전달 (Frontend 작업) |
| Ingress·Nginx (dev·prod) | `/oauth2/**`, `/login/oauth2/**`를 Backend로 전달 (인프라 작업, 현재 `/api`만 전달) |
| GitHub OAuth App | GitHub는 앱 하나에 콜백 주소를 하나만 등록할 수 있어 **환경마다 OAuth App을 따로** 만듦 (로컬·dev·prod). Google은 한 클라이언트에 여러 주소 등록 가능 |

**Backend 구현 메모**
- Spring 기본값은 OAuth 진행 상태(state)를 서버 세션에 저장하는데, DevFlow는 세션을 쓰지 않으므로(STATELESS) **쿠키 기반 `AuthorizationRequestRepository`**로 바꿉니다. 그래야 Pod가 여러 개여도 동작합니다.
- 성공·실패 핸들러(`AuthenticationSuccessHandler`, `AuthenticationFailureHandler`)에서 위 리다이렉트를 만듭니다.
- GitHub 로그인 시 `provider_login`(GitHub 아이디)을 저장해 두면, 커밋·PR 작성자와 DevFlow 팀원 연결(후속)에 그대로 쓸 수 있습니다.
- 환경 변수: `GITHUB_OAUTH_CLIENT_ID/SECRET`, `GOOGLE_OAUTH_CLIENT_ID/SECRET`, `FRONTEND_BASE_URL` (Secret)
- 저장: [ERD](ERD) 4.6 `user_identities`, `oauth_login_codes`. `users.password`는 소셜 전용 사용자를 위해 NULL 허용으로 변경

**구현 (BE-D, 2026-10-17)**

| 항목 | 내용 |
|------|------|
| 제공자 등록 | `GITHUB_OAUTH_CLIENT_ID/SECRET`, `GOOGLE_OAUTH_CLIENT_ID/SECRET`가 **있는 제공자만** 등록. 없으면 `/oauth2/authorization/{provider}` → `?error=oauth_failed` |
| 범위 | GitHub `read:user user:email` / Google `email profile` (openid를 쓰지 않아 ID 토큰 검증 없이 userinfo의 `email_verified` 사용) |
| 진행 상태 | 세션 대신 **HMAC 서명 쿠키**(`devflow_oauth2_request`, JSON, HttpOnly, SameSite=Lax, 5분). 돌아온 `state`가 다르면 `oauth_failed` |
| 이메일 확인 | GitHub `GET /user/emails`의 `primary`·`verified`, Google `email_verified` |
| 계정 규칙 | 연결된 계정 → 그 사용자 / 인증된 이메일 없음 → `email_not_available` / 같은 이메일 사용자 → 자동 연결, 단 같은 제공자의 **다른** 계정이 이미 연결돼 있으면 `account_conflict` / 없으면 새 사용자(비밀번호 없음, 이름은 제공자 이름 → 아이디 → 이메일 앞부분) |
| 1회용 code | 32바이트 난수(base64url), DB에는 SHA-256 해시만, 60초·1회(삭제 성공 시에만 교환), 10분마다 만료 행 정리 |
| 소셜 전용 사용자 | 이메일 로그인 시 401 `INVALID_CREDENTIALS` |
| 프록시 | Backend `server.forward-headers-strategy=framework`. compose Nginx는 `/oauth2/`, `/login/oauth2/`를 `Host $http_host`로 전달. **Vite 개발 서버(FE)·Ingress(인프라)도 두 경로 전달 필요** |
| 검증 | CI에서 WireMock GitHub OAuth로 가입·재로그인·자동 연결·`account_conflict`·`email_not_available`·`access_denied`·state 위조·미설정 제공자 확인 |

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
| T7 | `DELETE /api/projects/{projectId}/tasks/{taskId}` | — | OWNER 또는 담당자(10/14 확정). 그 외 팀원 403 `FORBIDDEN`, 없는 업무 404 `TASK_NOT_FOUND`. 응답 `data: null` |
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

| 2 | 작업 보드 칸 건수 (T1) | 상태별 전체 건수를 얻을 방법 미정 | `statusCounts` 사용 | 시안 "할 일 6 / 진행 중 5 / 완료 13" |
| 3 | 장애 상세 수치 (I1) | 제목, 경과 시간, 출처만 표시 | `summary`, `firing` 표시 | 시안 "p95 1.8초 (기준 1.0초)", "현재 안정화됨" |
| 4 | 현재 배포 (D1) | 커밋은 SHA만, 상태 배지는 배포 결과 | `commitMessage`, `health` 사용 | 시안 "7f3c2a1 로그인 만료 처리 추가", "정상 실행 중" |
| 5 | 소셜 로그인 (X1~X3) | 버튼 없음 (설계서 1.3: 구현 전 미표시) | 버튼과 `/oauth/callback` 화면 추가 | 시안 로그인 화면 |
| 6 | 장애 해결 (I6) | 버튼 없음 | "해결" 버튼 추가 (선택) | 확인 후 목록에서 내리기 |

**2026-10-14 @ssac-JW 확인: 1~6번 모두 OK.** 5번(소셜 로그인)과 6번(장애 해결)은 위 X1~X3, I6의 확정 규칙대로 구현합니다.

1번 외에는 모두 **필드·화면 추가**라 기존 코드는 그대로 동작합니다. 그 외 경로, 필드명, 상태 값은 모두 Frontend 코드를 그대로 따릅니다.

---

## 8. 결정이 필요한 항목

| # | 항목 | 제안 | 결정 |
|---|------|------|------|
| 1 | GitHub·GitLab 연결 시 접근 토큰 입력 | 입력받지 않음. 서버 공용 토큰(Secret) 사용 | |
| 2 | 업무 삭제 MEMBER 권한 | 담당자 본인만 허용 | ✅ 확정 (10/14, FE) |
| 3 | 연동 등록·해제 권한 | OWNER만 | ✅ 확정 (10/14, FE) |
| 4 | 장애 확인·담당자 지정 권한 | 팀원 전체 | ✅ 확정 (10/14, FE) |
| 5 | 3차 CI/CD 도구 | (팀 결정) — GitHub Actions면 C1·D1 출처만 바뀌고 응답 형식은 동일 | |
| 6 | 장애 수집 대상 | Alertmanager Webhook (I5) | |
| 7 | 업무 목록 응답 형식 변경 (7장) | `{ tasks, totalCount, statusCounts }` | ✅ 확정 (10/14, FE) |
| 8 | 소셜 로그인 범위 | GitHub·Google 둘 다 P2. 일정이 부족하면 GitHub만 | ✅ 확정 — 콜백 규칙은 X1~X3 (10/14) |
| 9 | 장애 자동 해결 규칙 | 확인된 장애는 30분 안정 시 자동 해결, 미확인은 유지 | ✅ 확정 — I6 표 (10/14) |
| 10 | 배포 이력 출처 | CI가 D3 Webhook으로 기록 (도구·클러스터와 무관) | |
| 11 | 클라우드·환경 상태 화면 (12장) | 대시보드에 환경 카드 + 모니터링에 "인프라" 탭 | ⏳ 화면 위치는 FE 구상 중. **E1~E3 응답 형식은 확정** (12.1~12.4) |

---

## 9. 공통 개선 (🛠, M2)

| # | 내용 | 이유 |
|---|------|------|
| 1 | 인증 실패를 `401` + JSON(`UNAUTHORIZED`)으로 응답 | 지금은 본문 없는 403이라 Frontend가 `/users/me`에서만 만료를 판단함 |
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
| M3~M4 | **P1-a': 배포 기록** | D3 Webhook + CI 배포 단계에 호출 추가 + Flyway V5 | CI 배포 1회 후 현재 배포·최근 배포 표시 |
| M4 (~10/30) | **P1-b: 운영 상태** | K1, K2, O1, I1~I3, I5 + Flyway V4 + 알림 규칙(13장 B-3, B-4) | 모니터링 화면이 실제 클러스터·Prometheus 데이터 표시, 테스트 알림이 장애로 등록 |
| M4~M5 | 클라우드·환경 상태 (결정 시) | 12장 E1~E3 (P1), E4·E5 (P2) | 대시보드·모니터링에서 dev·prod 환경 상태 확인 |
| M5 (~11/06) | P2 | G5 Webhook, 5장 API, X1~X3 소셜 로그인 + Flyway V6, I6 | PR Merge 시 업무 자동 `DONE`, GitHub·Google로 로그인 |
| 여유 시 | P3 | A4·A5, G6~G8, C2, D2, I4, E6 | — |

- M3~M4는 클러스터가 온프레미스(kubeadm)에서 AWS로 바뀌는 시기이므로, K8s·Prometheus 주소는 모두 환경변수로 받아 **환경이 바뀌어도 코드 변경 없이** 동작하게 합니다.
- 각 묶음은 GitHub Issue로 등록하고 `role/backend`, `area/backend` 라벨과 해당 마일스톤을 붙입니다.

---

## 11. 화면 시안 대조 결과

시안 6장에 보이는 값마다 어느 API·필드에서 오는지 대조했습니다. ✅ 기존 목록으로 충분, ➕ 이번에 추가.

### 11.1 로그인
| 시안 요소 | API·필드 | |
|-----------|----------|---|
| 이메일·비밀번호 로그인 | A2 | ✅ |
| "로그인이 만료됐어요" 안내 | 9장 #1: 인증 실패 시 401 JSON | ✅ (M2 개선) |
| GitHub로 계속하기, Google로 계속하기 | X1~X3 | ➕ |
| 회원가입 링크 | A1 | ✅ |

### 11.2 대시보드
| 시안 요소 | API·필드 | |
|-----------|----------|---|
| "이지민님, 오늘 확인할 것" | A3 `name` | ✅ |
| 마지막 수집 시각 | 각 응답의 `collectedAt` | ✅ |
| "주의가 필요한 항목이 1건 있어요. api 응답 시간이 14:20부터 기준(1.0초)을 넘고 있습니다." | I1 `status=OPEN` 개수, `title`, `occurredAt`, `metric.threshold` | ➕ `metric` |
| 내 작업: 제목, #이슈 번호, PR 상태 배지, 업무 상태 | T1 `assigneeId=나`, `issue`, `pullRequest.status` | ✅ |
| 최근 배포: 이미지 태그, 시각, 성공·실패 | D1 `size=3` | ✅ |
| 내 프로젝트: 이름, 설명, 멤버·소유자 | P2 `role` | ✅ |
| 프로젝트 만들기 버튼 | P1 + G1 + L1 | ✅ |

### 11.3 CI/CD
| 시안 요소 | API·필드 | |
|-----------|----------|---|
| 현재 배포 "정상 실행 중" | D1 최신 항목 `health` | ➕ |
| 이미지 태그, 리비전, 환경, 배포 시각 | D1 | ✅ |
| 커밋 "7f3c2a1 로그인 만료 처리 추가" | D1 `commitMessage` | ➕ |
| 저장소 연결 GitHub "연결됨", GitLab "매핑됨" | G2, L2 | ✅ |
| 진행 중 파이프라인 #318: 5단계, 단계별 소요 시간, 커밋·브랜치·시작 시각, "배포 중" | C1 `size=1`의 `stages[].startedAt/finishedAt`, `commitMessage` | ✅ |
| 파이프라인 이력: 번호, 브랜치, 커밋, 상태, "실패 (Test)", 시작, 소요 시간, "총 318건" | C1 `stages`(항상 포함), `totalCount` | ➕ 항상 `stages` |
| 배포 이력: 리비전, 태그, 커밋, 환경, 상태, 시각, "총 14건" | D1 `totalCount` | ✅ |
| 배포 이력이 실제로 쌓이는 경로 | D3 배포 기록 Webhook | ➕ |

### 11.4 프로젝트 만들기
| 시안 요소 | API·필드 | |
|-----------|----------|---|
| 이름, 설명 | P1 | ✅ |
| GitHub 저장소 주소, GitLab 프로젝트 경로 ("나중에 연결해도 돼요") | G1, L1 (선택 입력, 생성 후 이어서 호출) | ✅ |

### 11.5 작업 보드
| 시안 요소 | API·필드 | |
|-----------|----------|---|
| "전체 24개", 칸별 "할 일 6 / 진행 중 5 / 완료 13" | T1 `totalCount`, `statusCounts` | ➕ `statusCounts` |
| 제목 검색, 상태 칩, 담당자 필터, 최근 수정순 | T1 `keyword`, `status`, `assigneeId`, `sort` | ✅ |
| 카드: 제목, #이슈, PR 배지(리뷰 중·열림·머지됨), 담당자 | T2 `issue`, `pullRequest`, `assigneeName` | ✅ |
| 상세 패널: 설명, 담당자, GitHub 이슈, Pull Request "GitHub에서 보기" | T2 `description`, `issue.url`, `pullRequest.url` | ✅ |
| "24개 중 1-12", 페이지 이동 | T1 `page`, `size=12`, `totalCount` | ✅ |
| GitHub 이슈 가져오기, 작업 추가, 수정 | G3, G4, T3, T4~T6 | ✅ |

### 11.6 모니터링
| 시안 요소 | API·필드 | |
|-----------|----------|---|
| 1시간·6시간·24시간 | O1 `range` | ✅ |
| 열린 장애 "1건 확인 필요" | I1 `status=OPEN` 개수 | ✅ |
| 경고·긴급 배지, 제목 | I1 `severity`, `title` | ✅ |
| "p95 1.8초 (기준 1.0초), 14:20부터 12분째, 출처 Alertmanager" | I1 `summary`, `metric`, `occurredAt`, `source` | ➕ `summary`, `metric` |
| "13:05부터, 현재 안정화됨", 담당자 김민호, "확인함" | I1 `firing=false`, `assigneeId`, `status=ACKNOWLEDGED` | ➕ `firing` |
| 확인, 담당자 지정 버튼 | I2, I3 | ✅ |
| HTTP 요청 수(1시간) 18,420, 분당 평균 307 | O1 `httpRequestCount` (분당 평균은 Frontend 계산) | ✅ |
| 오류율 0.6%, 평균 응답 시간 1.5초, 레플리카 3/3 "모두 준비됨" | O1 `errorRate`, `avgResponseTimeMs`, `replicas` | ✅ |
| 추이: 오류율, 응답 시간, CPU·메모리 | O1 `series` | ✅ |
| 배포 상태 표: 목표·사용 가능·준비됨·최신 버전 | K1 | ✅ |
| 파드 표: 이름, 상태, 준비 1/1, 재시작, 생성, 이미지 | K2 | ✅ |

> 장애 시안의 "p95 1.8초"는 **p95 응답 시간**이고, 요약 카드의 "평균 응답 시간 1.5초"는 **평균**입니다. 두 값은 다른 지표이므로 알림 규칙은 p95로, 요약 카드는 평균으로 계산합니다(6.3, 13장 B-3).

---

## 12. 클라우드·환경 상태 API (E1~E3 형식 확정, E4~E6 제안)

DevFlow의 차별점은 **"작업이 배포되고, 서비스가 건강한지 한 곳에서 확인"**(로그인 시안 문구)입니다. 현재 시안은 **앱 단위**(배포, 파드, 앱 지표)까지 보여 주고, 앱을 받치는 **인프라 단위**(노드, 오토스케일, DB, 로드밸런서)와 **환경 구분**(온프레미스 dev / AWS prod)은 없습니다. 3차 커리큘럼(온프레미스 → AWS → 시나리오 검증)과 직접 맞물리는 부분이라 아래 API를 제안합니다. **E1~E3은 Frontend(@ssac-JW)가 인프라 상태 화면을 설계하면서 질문한 내용에 맞춰 응답 형식을 확정했습니다(2026-10-14).** 화면 위치는 Frontend가 구상 중입니다([8장](#8-결정이-필요한-항목) #11).

| # | API | 내용 | 데이터 출처 | 우선순위 |
|---|-----|------|-------------|----------|
| E1 | `GET /api/projects/{projectId}/environments` | 환경 목록과 환경별 요약: 상태(정상·경고·장애), 현재 배포 버전, 레플리카, 열린 장애 수 | D1, K1, I1을 환경별로 묶음 | P1 |
| E2 | `GET /api/projects/{projectId}/k8s/nodes?env=` | 노드 이름, 역할, Ready 여부, CPU·메모리 사용률, kubelet 버전 | kube-state-metrics, node-exporter (2차에 이미 수집 중) | P1 |
| E3 | `GET /api/projects/{projectId}/k8s/hpa?env=` | HPA 현재·목표·최소·최대 레플리카, 현재·목표 CPU | kube-state-metrics `kube_horizontalpodautoscaler_*` | P1 |
| E4 | `GET /api/projects/{projectId}/cloud/database?env=` | DB 상태, CPU, 연결 수, 남은 저장 공간, 최근 백업(스냅샷) 시각 | AWS RDS API + CloudWatch / 온프렘은 postgres_exporter | P2 |
| E5 | `GET /api/projects/{projectId}/cloud/load-balancer?env=` | 대상 정상·비정상 수, 5xx 수, 응답 시간 | AWS ELB API + CloudWatch / 온프렘은 Ingress Controller 지표 | P2 |
| E6 | `GET /api/projects/{projectId}/cloud/cost` | 이번 달 비용, 예산 대비 비율 | AWS Cost Explorer, Budgets | P3 |

### 12.1 공통 규칙 (확정 2026-10-14)

> ⚠️ **2026-10-17 변경**: 환경 목록·`env` 생략 규칙·연결 전 응답은 [14장 프로젝트별 클라우드 연결](#14-프로젝트별-클라우드-연결-확정안-2026-10-17) 14.2를 따릅니다. 아래 표의 "Backend 설정" 기준은 대체되었습니다.

| 항목 | 규칙 |
|------|------|
| `env` 값 | 고정값이 아니라 **E1 목록의 `name`을 그대로** 사용. 환경 목록은 Backend 설정(`devflow.environments`)에서 정함 (지금 계획: `dev`, `production`) |
| `env` 생략 | Backend가 떠 있는 환경 (K1, K2, O1의 기존 호출과 같음) |
| 없는 `env` | 404 `ENVIRONMENT_NOT_FOUND` |
| `collectedAt` | E1·E2·E3 모두 포함. 다른 운영 데이터와 같이 수집 시각·지연 표시에 사용 |
| health 값 | 배포(D1) `health`와 **같은 값**에 `UNKNOWN`만 추가: `HEALTHY`(정상) / `DEGRADED`(경고) / `DOWN`(장애) / `UNKNOWN`(확인 불가) |

### 12.2 E1. 환경 목록·요약
`GET /api/projects/{projectId}/environments` → 배열 (설정된 환경은 **항상 모두** 포함)

```json
[
  {
    "name": "dev",
    "label": "온프레미스 (kubeadm)",
    "health": "HEALTHY",
    "reason": null,
    "currentImageTag": "v0.9.4-a41e9d7",
    "lastDeployedAt": "2026-10-14T14:29:00+09:00",
    "replicas": { "ready": 2, "desired": 2 },
    "openIncidents": 0,
    "collectedAt": "2026-10-14T14:32:08+09:00"
  },
  {
    "name": "production",
    "label": "AWS",
    "health": "UNKNOWN",
    "reason": "UNREACHABLE",
    "currentImageTag": "v0.9.3-7f3c2a1",
    "lastDeployedAt": "2026-10-14T14:20:00+09:00",
    "replicas": null,
    "openIncidents": 1,
    "collectedAt": "2026-10-14T14:25:40+09:00"
  }
]
```

**health 판정**

| health | 조건 (위에서부터 먼저 맞는 것) |
|--------|-------------------------------|
| `UNKNOWN` | 환경의 Kubernetes·Prometheus에 연결할 수 없음, 또는 아직 배포가 없음 (`reason` 참고) |
| `DOWN` | Backend 준비 레플리카 0, 또는 `CRITICAL` 장애가 열려 있음 |
| `DEGRADED` | 준비 레플리카 < 목표, 또는 `WARNING` 장애가 열려 있음 |
| `HEALTHY` | 그 외 |

**데이터를 못 가져오는 환경, 배포가 없는 환경** — 목록에서 빼지 않고 `health: "UNKNOWN"`과 `reason`으로 구분합니다. 목록 API 전체는 항상 200입니다(한 환경 때문에 다른 환경까지 안 보이지 않도록).

| reason | 상황 | 필드 값 |
|--------|------|---------|
| `null` | 정상 수집 | 모든 값 채움 |
| `UNREACHABLE` | 그 환경의 Kubernetes·Prometheus 연결 실패 (예: prod에서 온프레미스 Prometheus 접근 불가) | `replicas: null`. `currentImageTag`·`lastDeployedAt`·`openIncidents`는 DevFlow DB 기록이라 그대로 채움. `collectedAt`은 **마지막으로 수집에 성공한 시각**(한 번도 없으면 `null`) |
| `NOT_DEPLOYED` | 아직 배포 기록이 없음 | `currentImageTag: null`, `lastDeployedAt: null`, `replicas: null` |

### 12.3 E2. 노드 상태
`GET /api/projects/{projectId}/k8s/nodes?env=dev`

```json
{
  "nodes": [
    { "name": "k8s-master", "roles": ["control-plane"], "ready": true, "cpuUsage": 38.5, "memoryUsage": 61.2, "kubeletVersion": "v1.31.2", "createdAt": "2026-10-13T10:00:00+09:00" },
    { "name": "k8s-worker-1", "roles": ["worker"], "ready": true, "cpuUsage": 55.0, "memoryUsage": 72.4, "kubeletVersion": "v1.31.2", "createdAt": "2026-10-13T10:05:00+09:00" },
    { "name": "k8s-worker-2", "roles": ["worker"], "ready": false, "cpuUsage": null, "memoryUsage": null, "kubeletVersion": "v1.31.2", "createdAt": "2026-10-13T10:05:00+09:00" }
  ],
  "collectedAt": "2026-10-14T14:32:08+09:00"
}
```

- `cpuUsage`, `memoryUsage`: % (0~100). 노드 지표를 못 가져오면 `null`
- `roles`: 노드 라벨 `node-role.kubernetes.io/*`에서 추출, 없으면 `["worker"]`

### 12.4 E3. HPA 상태
`GET /api/projects/{projectId}/k8s/hpa?env=production`

```json
{
  "hpas": [
    {
      "name": "backend-hpa",
      "target": "backend",
      "currentReplicas": 3,
      "desiredReplicas": 4,
      "minReplicas": 2,
      "maxReplicas": 6,
      "currentCpuUtilization": 72,
      "targetCpuUtilization": 60
    }
  ],
  "collectedAt": "2026-10-14T14:32:08+09:00"
}
```

- `currentCpuUtilization`, `targetCpuUtilization`: % (요청 대비). 지표 수집 전이면 `null`
- HPA가 없는 환경은 `"hpas": []`

**E2·E3 연결 실패** — 환경 하나를 지정해 조회하는 API라, 연결할 수 없으면 다른 운영 API와 같이 502 `EXTERNAL_API_ERROR`로 응답합니다(사용자용 `message` 포함). Frontend는 E1의 `reason: "UNREACHABLE"`로 미리 "확인 불가"를 표시할 수 있습니다.

### 12.5 E4. DB 상태 (구현 2026-10-17)
`GET /api/projects/{projectId}/cloud/database?env=production`

```json
{
  "source": "RDS",
  "identifier": "devflow-db",
  "engine": "PostgreSQL 17.2",
  "status": "AVAILABLE",
  "multiAz": true,
  "cpuUsage": 12.3,
  "connections": 8,
  "storageUsedGb": 4.21,
  "freeStorageGb": 15.79,
  "lastBackupAt": "2026-10-17T03:10:00+09:00",
  "collectedAt": "2026-10-17T21:00:05+09:00"
}
```

| source | 조건 | 값의 출처 |
|--------|------|-----------|
| `RDS` | 환경 설정에 `aws.region`이 있음 | RDS `DescribeDBInstances`(상태·엔진·Multi-AZ·할당 용량), `DescribeDBSnapshots`(automated, 최신 시각), CloudWatch `CPUUtilization`·`DatabaseConnections`·`FreeStorageSpace` |
| `PROMETHEUS` | 그 외(온프렘) | postgres_exporter `pg_up`(→ `AVAILABLE`/`UNAVAILABLE`), `pg_stat_database_numbackends`, `pg_database_size_bytes`, 백업 CronJob `kube_cronjob_status_last_successful_time{cronjob=~".*backup.*"}`. `cpuUsage`·`freeStorageGb`·`multiAz`·`identifier`는 `null` |

- `status`: RDS 값을 대문자·밑줄로(`available` → `AVAILABLE`, `backing-up` → `BACKING_UP`), 지표 없음 `UNKNOWN`

### 12.6 E5. 로드밸런서 상태 (구현 2026-10-17)
`GET /api/projects/{projectId}/cloud/load-balancer?env=production`

```json
{
  "source": "ALB",
  "name": "devflow-alb",
  "healthyTargets": 2,
  "unhealthyTargets": 0,
  "requestCount": 1200,
  "http5xxCount": 3,
  "avgResponseTimeMs": 120,
  "collectedAt": "2026-10-17T21:00:05+09:00"
}
```

| source | 값의 출처 |
|--------|-----------|
| `ALB` | `DescribeTargetHealth`(healthy/그 외), CloudWatch `RequestCount`, `HTTPCode_Target_5XX_Count + HTTPCode_ELB_5XX_Count`, `TargetResponseTime` (최근 5분 값) |
| `PROMETHEUS` | Traefik `traefik_service_requests_total`(5분 증가량, `code=~"5.."`), `traefik_service_request_duration_seconds`, 대상 수 = 네임스페이스 Deployment 준비·미준비 레플리카 합 |

- E4·E5 공통: `env` 규칙은 12.1과 같음, 30초 캐시, 조회 실패 502 `EXTERNAL_API_ERROR` / 504 `EXTERNAL_API_TIMEOUT`
- AWS 설정(환경변수): `AWS_REGION_PRODUCTION`, `AWS_RDS_INSTANCE_ID`, `AWS_ALB_ARN`, `AWS_ALB_TARGET_GROUP_ARN`. 자격 증명은 기본 체인(IRSA·인스턴스 프로파일), 키를 저장하지 않음
- 온프렘에서 E4·E5를 보려면 postgres_exporter·Traefik 지표 수집 필요(인프라)

**E2·E3 PromQL**
| 값 | PromQL |
|----|--------|
| 노드 Ready | `kube_node_status_condition{condition="Ready",status="true"}` |
| 노드 CPU % | `100 - avg by (instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100` |
| 노드 메모리 % | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` |
| HPA 현재·목표 | `kube_horizontalpodautoscaler_status_current_replicas`, `..._status_desired_replicas`, `..._spec_min_replicas`, `..._spec_max_replicas` |

**환경을 여러 개 보는 방법**
- Backend 설정에 환경 목록을 둡니다: `devflow.environments[0].name=dev`, `.prometheus-url=...`, `.k8s-api-url=...` (토큰은 Secret).
- K1, K2, O1에도 선택 파라미터 `env`를 추가합니다(없으면 Backend가 떠 있는 환경). **기존 Frontend 호출은 그대로 동작**합니다.
- prod(AWS)의 DevFlow가 dev(온프레미스) Prometheus를 조회하려면 네트워크 경로(VPN, 공개 주소 + 인증)가 필요합니다. 연결이 어렵다면 각 환경 Prometheus의 요약 값을 CI나 Prometheus remote write로 한쪽에 모으는 방식도 검토합니다(인프라 담당과 결정).
- E4·E5는 AWS 환경에서 AWS SDK를 쓰므로 Backend에 **읽기 전용 IAM 역할**(EKS면 IRSA, EC2면 인스턴스 프로파일)이 필요합니다. 권한: `rds:DescribeDBInstances`, `rds:DescribeDBSnapshots`, `elasticloadbalancing:DescribeTargetHealth`, `cloudwatch:GetMetricData`. (E6 비용·`ce:GetCostAndUsage`는 범위 제외)

---

## 14. 프로젝트별 클라우드 연결 (확정안 2026-10-17)

> **왜 바꾸나** — 12장까지의 운영 상태 API(K1·K2·O1·E1~E5)는 Backend **서버 설정**(`devflow.ops.environments`)의 환경 하나를 모든 프로젝트가 함께 봤습니다. 그래서 어떤 프로젝트든 DevFlow를 운영하는 **우리 클러스터**만 보였고, 아무 사용자나 프로젝트를 만들면 우리 인프라 상태를 볼 수 있었습니다. DevFlow의 목표는 **각 팀이 자기 프로젝트에 자기 클라우드를 연결해 배포·운영 상태를 보는 것**이므로, 환경을 **프로젝트별 설정**으로 옮깁니다.
>
> **Frontend 영향** — 기존 화면 API의 **응답 형식은 그대로**입니다. 바뀌는 것은 ① 새 설정 API(14.1, 14.3) ② 연결 전 응답(14.2: `CLOUD_NOT_CONNECTED`, E1 빈 배열, `reason: NOT_CONNECTED`)입니다.

### 14.1 클라우드 환경 설정 API (CL1~CL5)

| # | API | Method | 경로 | 권한 |
|---|-----|--------|------|------|
| CL1 | 환경 목록 | GET | `/api/projects/{projectId}/cloud/environments` | 팀원 |
| CL2 | 환경 등록 | POST | `/api/projects/{projectId}/cloud/environments` | OWNER |
| CL3 | 환경 수정 | PUT | `/api/projects/{projectId}/cloud/environments/{environmentId}` | OWNER |
| CL4 | 환경 삭제 | DELETE | `/api/projects/{projectId}/cloud/environments/{environmentId}` | OWNER |
| CL5 | 연결 확인 | POST | `/api/projects/{projectId}/cloud/environments/{environmentId}/test` | OWNER |

> 경로 주의: 기존 E1 `GET /api/projects/{projectId}/environments`는 **상태 요약**(그대로), CL1은 **연결 설정**입니다.

**CL2·CL3 요청**
```json
{
  "name": "dev",
  "label": "온프레미스 (kubeadm)",
  "isDefault": true,
  "prometheus": { "url": "http://prometheus.monitoring.svc:9090", "token": "선택" },
  "kubernetes": { "namespace": "devflow", "appDeployment": "backend", "metricsJob": "backend", "nodeLabel": "node" },
  "aws": {
    "region": "ap-northeast-2",
    "roleArn": "arn:aws:iam::123456789012:role/devflow-readonly",
    "rdsInstanceId": "devflow-db",
    "loadBalancerArn": "arn:aws:elasticloadbalancing:...:loadbalancer/app/devflow-alb/...",
    "targetGroupArn": "arn:aws:elasticloadbalancing:...:targetgroup/devflow-tg/..."
  }
}
```

| 필드 | 규칙 |
|------|------|
| `name` | 필수, 영문 소문자·숫자·`-` 1~30자(`^[a-z0-9][a-z0-9-]{0,29}$`), 프로젝트 안에서 중복 불가(409 `DUPLICATE_ENVIRONMENT`). 화면의 `env` 파라미터·배포 기록 `environment`·알림 `devflow_env`와 같은 값 |
| `label` | 선택, 50자 이하 (없으면 `name`) |
| `isDefault` | 선택. 처음 등록한 환경은 자동 기본. `true`로 보내면 다른 환경의 기본 해제 |
| `prometheus` | 선택(`null` = 미연결). `url`은 `http`/`https` 300자 이하. `token`은 Bearer 토큰(선택) — **저장 시 암호화, 응답에 내려가지 않음**. CL3에서 `token`을 **생략하면 유지**, `""`이면 삭제 |
| `kubernetes` | 선택. `namespace` 기본 `default`, `appDeployment`(실행 상태·레플리카를 볼 Deployment, 없으면 replicas·health를 계산하지 않음), `metricsJob`(O1의 Prometheus job, 기본 = `appDeployment`), `nodeLabel` 기본 `node` |
| `aws` | 선택(`null` = AWS 미사용). 있으면 `region`, `roleArn` 필수. **접근 키는 받지 않음** — DevFlow가 이 역할을 AssumeRole(ExternalId 포함)해서 읽기 전용으로 조회 |

**CL1·CL2·CL3 응답 (환경 객체)**
```json
{
  "id": 3,
  "name": "dev",
  "label": "온프레미스 (kubeadm)",
  "isDefault": true,
  "prometheus": { "url": "http://prometheus.monitoring.svc:9090", "hasToken": true },
  "kubernetes": { "namespace": "devflow", "appDeployment": "backend", "metricsJob": "backend", "nodeLabel": "node" },
  "aws": null,
  "awsTrust": { "principalArn": "arn:aws:iam::111122223333:role/devflow-backend", "externalId": "devflow-7Kq2…" },
  "createdAt": "2026-10-17T22:30:00+09:00",
  "updatedAt": "2026-10-17T22:30:00+09:00"
}
```
- `awsTrust`: 사용자가 자기 AWS 계정에 만들 **읽기 전용 역할의 신뢰 정책**에 넣을 값. `externalId`는 환경마다 DevFlow가 만들고 바뀌지 않음. `principalArn`은 DevFlow Backend의 AWS 주체(서버 설정, 없으면 `null`)
- CL1은 기본 환경 먼저, 그다음 등록순

**CL5 연결 확인 응답**
```json
{
  "prometheus": { "status": "OK", "message": "Prometheus 응답 정상 (up 대상 12개)" },
  "aws": { "status": "NOT_CONFIGURED", "message": null },
  "checkedAt": "2026-10-17T22:31:00+09:00"
}
```
`status`: `OK` / `FAILED` / `NOT_CONFIGURED`. 실패해도 200(결과를 보여 주는 API). Prometheus는 `count(up)`, AWS는 AssumeRole 성공 여부로 확인.

**오류**: 400 `INVALID_REQUEST`(형식), 400 `INVALID_CLOUD_TARGET`(차단된 주소, 14.4), 403(OWNER 아님), 404 `ENVIRONMENT_NOT_FOUND`, 409 `DUPLICATE_ENVIRONMENT`

### 14.2 운영 상태 API 동작 변경 (응답 형식은 그대로)

| 항목 | 변경 전 (12.1) | 변경 후 |
|------|----------------|---------|
| 환경 목록 | 서버 설정 `devflow.ops.environments` | **그 프로젝트에 등록된 환경(CL1)만** |
| `env` 생략 | Backend가 떠 있는 환경 | **프로젝트 기본 환경** |
| 등록된 환경이 없음 | — | E1 → `200 []` / K1·K2·O1·E2~E5 → **404 `CLOUD_NOT_CONNECTED`** |
| 환경은 있지만 필요한 연결이 없음 | 502 | E1 → `health: UNKNOWN`, **`reason: NOT_CONNECTED`**(새 값) / K1·K2·O1·E2·E3(Prometheus 필요)·E4·E5(AWS 또는 Prometheus 필요) → **404 `CLOUD_NOT_CONNECTED`** + 어떤 연결이 없는지 `message` |
| 없는 `env` | 404 `ENVIRONMENT_NOT_FOUND` | 그대로 |
| D1 `health` | 서버 환경 기준 | 배포 기록의 `environment`와 **같은 이름의 프로젝트 환경**의 `appDeployment` 레플리카 기준(없으면 `null`) |
| 장애 `environment` | 라벨 `devflow_env`, 없으면 서버 현재 환경 | 라벨 `devflow_env`, 없으면 **프로젝트 기본 환경 이름**(없으면 `null`) |
| E4·E5 | 서버 AWS 설정 | 환경의 `aws`가 있으면 AssumeRole로 AWS, 없으면 그 환경 Prometheus |

E1 `reason` 전체: `null` / `NOT_CONNECTED`(Prometheus 미연결) / `UNREACHABLE`(연결 실패) / `NOT_DEPLOYED`(배포 기록 없음).

### 14.3 프로젝트별 Webhook 토큰 (WT1·WT2)

| # | API | Method | 경로 | 권한 |
|---|-----|--------|------|------|
| WT1 | 토큰 목록 | GET | `/api/projects/{projectId}/webhook-tokens` | OWNER |
| WT2 | 토큰 발급·재발급 | POST | `/api/projects/{projectId}/webhook-tokens/{type}` (`deployment` / `alertmanager`) | OWNER |

- WT1 응답: `[{ "type": "deployment", "createdAt": "...", "lastUsedAt": "..." | null }]` (발급 안 된 종류는 빠짐, 토큰 원문 없음)
- WT2 응답: `{ "type": "deployment", "token": "dfw_…", "createdAt": "..." }` — **원문은 이때 한 번만**. 다시 발급하면 이전 토큰은 즉시 무효. 저장은 SHA-256 해시만
- **D3·I5에서 사용**: `Authorization: Bearer {프로젝트 토큰}` → 토큰으로 프로젝트를 정함
  - D3: 본문 `projectId` 생략 가능, 넣으면 토큰의 프로젝트와 같아야 함(다르면 403)
  - I5: `devflow_project_id` 라벨 불필요. 라벨이 다른 프로젝트를 가리키는 알림은 건너뜀
  - 서버 토큰(`DEPLOY_WEBHOOK_TOKEN`, `ALERTMANAGER_WEBHOOK_TOKEN`)은 **운영자용으로 유지**(이때는 `projectId`·라벨 필수)

### 14.4 보안 규칙
| 항목 | 규칙 |
|------|------|
| Prometheus 토큰 | AES-GCM 암호화 저장(키 `DEVFLOW_ENCRYPTION_KEY`, 없으면 JWT 비밀값에서 파생 + 경고 로그). 응답·로그에 원문 없음 |
| AWS | 접근 키를 받지 않음. 사용자 계정의 읽기 전용 역할을 `ExternalId`와 함께 AssumeRole. DevFlow 주체 ARN은 서버 설정 `DEVFLOW_AWS_PRINCIPAL_ARN`(화면 안내용) |
| 사용자 입력 주소 호출(SSRF) | 루프백(127.0.0.0/8, ::1), 링크 로컬·클라우드 메타데이터(169.254.0.0/16, fe80::/10, fd00:ec2::254), 0.0.0.0, 멀티캐스트는 **항상 차단**. 사설망(10/8, 172.16/12, 192.168/16, fc00::/7)은 `DEVFLOW_CLOUD_ALLOW_PRIVATE_NETWORK`(기본 `true`, 온프렘 시연용 — 공개 서비스는 `false`). 저장할 때와 **호출할 때마다** DNS 결과로 확인. 리다이렉트 따라가지 않음 |
| 권한 | 연결 설정·토큰: OWNER / 운영 상태 조회: 팀원 |

### 14.5 Frontend 작업 (Issue #29에 추가)
- [ ] 프로젝트 설정 "클라우드 연결": 환경 목록(CL1), 등록·수정·삭제(CL2~CL4), "연결 확인" 버튼(CL5). AWS 영역에 `awsTrust`(주체 ARN·ExternalId 복사) 안내
- [ ] "Webhook 토큰": 종류별 발급 버튼(WT2) → 토큰을 한 번만 보여 주고 복사, 목록(WT1)에 발급·마지막 사용 시각
- [ ] `CLOUD_NOT_CONNECTED`(404) → 각 운영 패널에 "클라우드를 연결하면 배포·운영 상태가 보여요" + 설정으로 이동(OWNER만 버튼)
- [ ] E1 `[]` → 환경 카드 "연결된 환경 없음", `reason: NOT_CONNECTED` 표시 추가

### 14.6 인프라 영향 (Issue #30)
- Backend 서버 설정의 `PROMETHEUS_URL_*`, `AWS_*`(E4·E5) 대신 **팀 프로젝트에서 CL2로 환경 등록** (예: dev = 온프렘 Prometheus)
- 배포 기록·Alertmanager는 **WT2로 발급한 프로젝트 토큰** 사용 권장(라벨 `devflow_project_id` 불필요)
- Backend 환경변수 추가: `DEVFLOW_ENCRYPTION_KEY`(Secret, 32바이트 base64), `DEVFLOW_AWS_PRINCIPAL_ARN`(ConfigMap), `DEVFLOW_CLOUD_ALLOW_PRIVATE_NETWORK`
- AWS(M4·M5): 사용자(우리 팀) 계정에 읽기 전용 역할 생성 → 신뢰 정책에 DevFlow Backend 주체 + ExternalId. Backend 역할에는 `sts:AssumeRole` 권한

### 14.7 저장 (ERD V7)
- `project_cloud_environments`: 위 설정 + `prometheus_token_enc`, `aws_external_id`, UNIQUE(`project_id`, `name`)
- `project_webhook_tokens`: `project_id`, `type`, `token_hash`(UNIQUE), `created_at`, `last_used_at`, UNIQUE(`project_id`, `type`)

---

## 15. 업무 첨부파일 (A1~A4, 2026-10-27)

3차 계획 4번(파일 첨부). 업무 수정 모달에서 파일을 올리고 받는다. 저장소는 AWS는 S3(#59 버킷), compose·온프렘은 Backend 로컬 디렉터리.

| # | API | Method | URL | 권한 | 응답 |
|---|---|---|---|---|---|
| A1 | 목록 | GET | `/api/projects/{projectId}/tasks/{taskId}/attachments` | 팀원 | `AttachmentResponse[]` (올린 순) |
| A2 | 업로드 | POST | `/api/projects/{projectId}/tasks/{taskId}/attachments` | 팀원 | 201 `AttachmentResponse` |
| A3 | 다운로드 주소 | GET | `/api/projects/{projectId}/tasks/{taskId}/attachments/{attachmentId}/download` | 팀원 | `{ url, expiresAt }` |
| A4 | 삭제 | DELETE | `/api/projects/{projectId}/tasks/{taskId}/attachments/{attachmentId}` | 올린 사람 또는 OWNER | `data: null` |
| A5 | 파일 직접 받기 | GET | `/api/projects/{projectId}/tasks/{taskId}/attachments/{attachmentId}` | 팀원 | 파일 본문 스트리밍 (`Content-Disposition: attachment`, `no-store`). A3 주소를 쓸 수 없을 때의 대안 (#78) |

### 15.1 A2 업로드
- `Content-Type: multipart/form-data`, 파트 이름 **`file`** 하나 (여러 개는 한 번에 하나씩)
- 크기: 파일 **10MB 이하**(`ATTACHMENT_MAX_FILE_SIZE`), 업무 하나에 **20개까지**
- 파일 이름은 경로·제어 문자를 지우고 255자까지 저장. 형식이 이상한 `contentType`은 `application/octet-stream`

### 15.2 응답 형식
```json
{
  "id": 7, "taskId": 12, "fileName": "회의 메모.txt", "contentType": "text/plain",
  "size": 20, "uploaderId": 3, "uploaderName": "팀원", "createdAt": "2026-10-27T14:00:00+09:00"
}
```
- A3: `{ "url": "...", "expiresAt": "2026-10-27T14:05:00+09:00" }` — **유효 5분**. 화면은 이 주소로 바로 이동(`window.location.href = url` 또는 `<a href={url}>`)하면 파일이 내려온다. 인증 헤더는 필요 없다.
  - AWS(S3): S3 presigned URL(다른 도메인, CORS 불필요)
  - compose·온프렘: `/api/attachments/files/{서명 토큰}` (같은 도메인)
- 버튼을 누를 때마다 A3을 새로 호출한다(주소를 저장해 두지 않음).

### 15.3 오류
| 상황 | 상태 | code |
|---|---|---|
| 빈 파일, `file` 파트 없음, multipart 아님 | 400 | `INVALID_REQUEST` |
| 10MB 초과 | 413 | `ATTACHMENT_TOO_LARGE` |
| 업무당 20개 초과 | 400 | `ATTACHMENT_LIMIT_EXCEEDED` |
| 없는 첨부파일·만료되거나 위조된 다운로드 주소 | 404 | `ATTACHMENT_NOT_FOUND` |
| 다른 팀원 파일 삭제 (OWNER 아님) | 403 | `FORBIDDEN` |
| 저장소 오류 (S3 장애 등) | 502 | `ATTACHMENT_STORAGE_ERROR` |

### 15.4 동작 규칙
- 업무를 삭제(T7)하면 첨부파일도 저장소 파일까지 함께 지운다.
- 업로드 중 DB 저장이 실패하면 이미 올린 저장소 파일을 지운다(#78).
- 저장소 `memory`(기본값)는 테스트용이다. 레플리카가 2개 이상이면 `s3` 또는 PVC를 붙인 `local`을 쓴다.
- 저장 위치(키): `projects/{projectId}/tasks/{taskId}/{uuid}` — 원래 파일 이름은 DB에만 둔다.
- AWS 설정: `ATTACHMENT_STORAGE=s3`, `ATTACHMENT_S3_BUCKET`, `ATTACHMENT_S3_REGION`, Backend IRSA에 버킷 `/*` 대상 `s3:PutObject`·`s3:GetObject`·`s3:DeleteObject` ([Backend-배포-설정](Backend-배포-설정) 1.2)

### 15.5 Frontend 타입 (참고)
```ts
export interface Attachment {
  id: number
  taskId: number
  fileName: string
  contentType: string
  size: number
  uploaderId: number
  uploaderName: string
  createdAt: string
}
export interface AttachmentDownload { url: string; expiresAt: string }

export const getAttachments = (projectId: number | string, taskId: number | string) =>
  api.get<ApiResponse<Attachment[]>>(`/projects/${projectId}/tasks/${taskId}/attachments`)

export const uploadAttachment = (projectId: number | string, taskId: number | string, file: File) => {
  const form = new FormData()
  form.append('file', file)
  return api.post<ApiResponse<Attachment>>(`/projects/${projectId}/tasks/${taskId}/attachments`, form)
}

export const getAttachmentDownload = (projectId: number | string, taskId: number | string, attachmentId: number) =>
  api.get<ApiResponse<AttachmentDownload>>(`/projects/${projectId}/tasks/${taskId}/attachments/${attachmentId}/download`)

export const deleteAttachment = (projectId: number | string, taskId: number | string, attachmentId: number) =>
  api.delete<ApiResponse<null>>(`/projects/${projectId}/tasks/${taskId}/attachments/${attachmentId}`)
```
- `FormData`를 넘기면 axios가 `Content-Type`(boundary 포함)을 직접 정하므로 헤더를 지정하지 않는다.

## 16. C1 파이프라인 단계 배정 규칙 (최종, 2026-11-05)

`GithubActionsMapper`가 GitHub Actions의 Job·Step 결과를 화면의 5단계(BUILD·TEST·IMAGE·VERIFY·DEPLOY)로 나누는 규칙입니다. 처음에는 **Job 이름**에 든 단어로 나눴는데, `Verify branch and deployment settings`(사전 검사)가 DEPLOY 성공으로, `Build and publish to S3 + CloudFront`(AWS 인증 실패)가 BUILD·IMAGE 실패로 보이는 문제가 있었습니다(@cheesemango1 제보, #88에서 수정).

| 규칙 | 내용 |
|---|---|
| Step 우선 | Job에 Step 정보가 있으면 **Step 이름**으로 단계를 정한다. `Set up job`, `Complete job`, `Post …`는 제외 |
| 단어 단위 비교 | 이름을 단어로 나눠 키워드와 같은지 본다 (`deployment` ≠ `deploy`) |
| 키워드 | BUILD `build`·`compile` / TEST `test`·`tests` / IMAGE `image`·`images`·`docker`·`ghcr`·`ecr`·`publish` / VERIFY `verify`·`scan`·`smoke`·`lint`·`check`·`trivy`·`security`·`require` / DEPLOY `deploy`·`release`·`argo`·`gitops`·`rollout`·`s3`·`cloudfront`·`aws`·`kubectl`·`helm` |
| 키워드 없는 Step | `Checkout`, `Install` 등은 같은 Job의 **다음** 키워드 Step 단계를 따른다(없으면 이전) |
| 건너뛴 Step | `skipped`는 같은 단계에 다른 Step이 있으면 집계에서 뺀다. 모두 건너뛰었으면 `PENDING` |
| Step 정보 없음 | 대기 중인 Job 등은 기존처럼 Job 이름으로 배정 (한 Job이 여러 단계에 걸칠 수 있음) |

실제 실행 결과로 확인: Deploy Frontend 실패 실행 → BUILD 성공 · VERIFY 성공 · **DEPLOY 실패** (실제와 일치).

---

## 13. Backend 추가 개발 항목 (API 외)

API를 만들기 위해 함께 개발해야 하는 내부 구조, 설정, 데이터, 테스트 항목입니다.

### A. 구조
| # | 항목 | 내용 | 시점 |
|---|------|------|------|
| A-1 | 패키지 구조 | 기존 `auth`, `user`, `project`, `member`, `task`에 `integration`(github, gitlab), `cicd`, `deployment`, `kubernetes`, `monitoring`, `incident`, `webhook`, `oauth`, `environment` 추가. 외부 호출은 `integration.*.client`에만 둠 | M3 |
| A-2 | 권한 검사 공통화 | `ProjectAuthorizationService`(`requireMember`, `requireOwner`, `requireTaskEditor`)로 서비스마다 흩어진 팀원·OWNER 확인을 모음 (Issue #147 4-3) | M3 |
| A-3 | 시간 타입 | 3차 신규 응답 DTO는 `OffsetDateTime`(+09:00) 사용 (2.3) | M3 |

### B. 외부 연동·수집
| # | 항목 | 내용 | 시점 |
|---|------|------|------|
| B-1 | 외부 클라이언트 | ✅ PR #24: `GithubClient`, `PrometheusClient`(K8s 상태 포함). Spring `RestClient` + 연결 2초·응답 5초 타임아웃, 실패 502/504. 캐시 `CACHE_TYPE=memory\|redis`(Redis 장애 시 캐시 없이 조회). GitLab·Kubernetes 클라이언트는 만들지 않음. (E4·E5) `AwsClient`는 BE-E | M3 |
| B-2 | 장애 격리·캐시 | Resilience4j CircuitBreaker(연속 실패 시 30초 차단 후 502), Caffeine 캐시(파이프라인 15초, K8s 10초, 모니터링 30초, 이슈 60초). `collectedAt`은 캐시에 저장된 시각 | M3~M4 |
| B-3 | 알림 규칙 (인프라와 협업) | Prometheus 알림 규칙에 DevFlow용 라벨·주석 추가: `labels.devflow_project_id`, `labels.severity`, `annotations.summary`, `annotations.description`, `annotations.current_value`, `annotations.threshold`, `annotations.unit`. 시안 기준 규칙 예: p95 응답 시간 > 1.0초 5분 지속(WARNING), 파드 재시작 15분 내 3회 이상(CRITICAL), 오류율 > 5%(CRITICAL), 레플리카 준비 < 목표(WARNING) | M4 |
| B-4 | Alertmanager 연결 (인프라와 협업) | Alertmanager `receivers`에 webhook(`http://backend-service.devflow.svc.cluster.local:8080/api/webhooks/alertmanager`) 추가, `send_resolved: true`, `http_config.authorization`(Bearer `ALERTMANAGER_WEBHOOK_TOKEN`) | M4 |
| B-5 | 배포 기록 단계 (CI와 협업) | CI 배포 작업 마지막에 D3 호출 추가 (`curl -H "Authorization: Bearer $DEPLOY_WEBHOOK_TOKEN" ...`). GitLab·GitHub Actions 어느 쪽이든 같은 요청 | M3~M4 |
| B-6 | 장애 자동 해결 스케줄러 | `@Scheduled`(1분)로 `ACKNOWLEDGED`이면서 `firing=false` 30분 지난 장애를 `RESOLVED` 처리 | M4 |
| B-7 | GitHub Webhook 처리 | 서명 검증, 중복 방지, 이벤트별 처리(G5)를 `@Async`로 분리해 GitHub에 빠르게 202 응답 | M5 |

### C. 보안·권한
| # | 항목 | 내용 | 시점 |
|---|------|------|------|
| C-1 | 인증 응답 | `AuthenticationEntryPoint`로 401 JSON(`UNAUTHORIZED`), `AccessDeniedHandler`로 403 JSON (9장 #1) | M2 — PR 진행 중 |
| C-2 | CORS·정상 종료 | 프론트 주소 기준 CORS, `server.shutdown: graceful` + `spring.lifecycle.timeout-per-shutdown-phase: 20s` | M2 |
| C-3 | Webhook 경로 보호 | `/api/webhooks/**`는 JWT 대신 서명·공유 토큰으로 인증. Alertmanager·배포 Webhook은 Ingress에서 외부 노출 차단 | M4 |
| C-4 | ~~Kubernetes 권한~~ | ⛔ 필요 없음 (2026-10-15): 클러스터 상태를 Prometheus로 조회하도록 바꿈 | — |
| C-5 | 비밀값 | 2.5·9장 #5 환경 변수 + `DEPLOY_WEBHOOK_TOKEN`, `GITHUB_OAUTH_*`, `GOOGLE_OAUTH_*`, `FRONTEND_BASE_URL`. 모두 Kubernetes Secret, 저장소에는 `*.example`만 | M3~M5 |
| C-6 | JWT 기본값 제거 | dev·prod 프로필에서 `JWT_SECRET` 기본값 없이 필수 값으로 | M2 |
| C-7 | 소셜 로그인 | Spring Security OAuth2 Client, 쿠키 기반 `AuthorizationRequestRepository`(세션 미사용), 성공·실패 핸들러(1회용 code·`?error=` 리다이렉트), 1회용 code DB 저장(60초, 1회), 환경별 OAuth App·`FRONTEND_BASE_URL` | M5 |

### D. 데이터 (Flyway 마이그레이션)
| 버전 | 내용 | 관련 API |
|------|------|----------|
| V1 | 현재 스키마 기준선 | — |
| V2 | 조회 인덱스 (`tasks(project_id, status)` 등) | T1 |
| V3 | `project_integrations`, `external_task_links`, `webhook_deliveries` | G1~G5, L1~L3, T2 |
| V4 | `incidents` (+ `summary`, `metric_*`, `firing`) | I1~I6 |
| V5 | `deployments` | D1, D3 |
| V6 | `user_identities`, `oauth_login_codes`, `users.password` NULL 허용 | X1~X3 |
| V7 | `refresh_tokens` (P3) | A4, A5 |

테이블 상세는 [ERD](ERD) 4장을 따릅니다.

### E. 테스트·품질
| # | 항목 | 내용 | 시점 |
|---|------|------|------|
| E-1 | 통합 테스트 | Testcontainers PostgreSQL로 Repository·Service 테스트, CI 테스트 통과를 머지 조건으로 (마일스톤 M3 BE3) | M3 |
| E-2 | 외부 API 테스트 | WireMock으로 GitHub·GitLab·Prometheus 응답과 장애(타임아웃, 500)를 흉내 내 502/504 처리 확인 | M3~M4 |
| E-3 | API 테스트 | 기존 Postman 컬렉션에 3차 API 추가, CI에서 Newman으로 실행 (Issue #147 4-13) | M4 |
| E-4 | N+1 방지 | 업무 목록에서 담당자·이슈 링크를 `fetch join` 또는 `@EntityGraph`로 한 번에 조회, 페이지 쿼리 수 확인 | M3 |
| E-5 | Backend 자체 지표 | 외부 호출 시간·실패 수를 Micrometer 지표(`devflow_external_api_seconds`)로 노출해 Grafana에서 확인 | M4 |
| E-6 | 성능 측정 | k6로 업무 목록·모니터링 API 측정, 캐시 적용 전후 비교 (마일스톤 M6 BE6) | M6 |

---

## 변경 이력

| 날짜 | 내용 | 작성 |
|------|------|------|
| 2026-11-12 | **최종 갱신**: 구현 현황을 최종 상태로(BE-E~H, T6·T7, 캐시 안정화, 품질), 구현하지 않은 항목 정리, A5 스트리밍 다운로드·업로드 실패 정리(#78), **16장 C1 단계 배정 규칙**(#88) | @alberione1110 |
| 2026-10-27 | **15장 업무 첨부파일** 추가: A1~A4, 업로드 10MB·업무당 20개, 다운로드는 5분짜리 주소(S3 presigned / 로컬 서명), 업무 삭제 시 정리, FE 타입 | @alberione1110 |
| 2026-10-17 | **14장 프로젝트별 클라우드 연결** 추가: 환경 설정 CL1~CL5, 프로젝트 Webhook 토큰 WT1·WT2, 운영 상태 API를 서버 설정 대신 프로젝트 환경 기준으로(연결 전 404 `CLOUD_NOT_CONNECTED`, E1 `[]`·`NOT_CONNECTED`), 보안 규칙(암호화·AssumeRole·SSRF 차단). 12.1 일부 대체 | @alberione1110 |
| 2026-10-17 | BE-D 소셜 로그인 구현 메모(X1~X3), E4·E5 응답 형식 확정·구현(12.5, 12.6: AWS는 RDS·ALB, 온프렘은 Prometheus) | @alberione1110 |
| 2026-10-15 | 구현 현황·범위 결정 표 추가(BE-A~C 완료, PR #19·#23·#24). K1·K2 출처를 Kubernetes API → Prometheus(kube-state-metrics)로 변경, C-4 권한 불필요, Alertmanager 주소를 실제 Service(`backend-service`)로 수정, B-1 클라이언트 구성 반영 | @alberione1110 |
| 2026-10-15 | FE 요청 반영: 장애 객체에 `projectId`·`projectName` 추가, I7 내 전체 프로젝트 장애 조회 추가(`openCount`, 쉼표 `status`), I2 중복 확인은 200으로 변경 | @alberione1110 |
| 2026-10-14 | FE 2차 확인 반영: E1~E3 응답 형식 확정(health 값 공유 + `UNKNOWN`, `reason`, 미수집·미배포 환경 처리, `env` 규칙, `collectedAt`), 업무 목록 `totalCount`·`page` 기준, 파이프라인 `commitMessage` 포함, 응답 시간 필드명 확인 | @alberione1110 |
| 2026-10-14 | FE 확인 반영: 7장 1~6번·권한 정책·업무 목록 형식 확정. 소셜 로그인 콜백 규칙(실패 형식, 같은 이메일 자동 연결, 1회용 code 60초·DB 저장, 환경별 주소) 확정. 장애 해결 버튼·자동 해결 규칙 확정 | @alberione1110 |
| 2026-10-14 | 화면 시안 6장 대조: 업무 상태별 건수, 배포 커밋 메시지·실행 상태, 장애 상세 수치·안정화 여부, 소셜 로그인, 장애 해결, 배포 기록 Webhook 추가. 클라우드·환경 상태 API 제안(12장)과 API 외 개발 항목(13장) 추가 | @alberione1110 |
| 2026-10-14 | 최초 작성: Frontend 3차 구현(PR #13) 호출 코드·타입·목 응답을 기준으로 Backend 구현 API 전체 정리 | @alberione1110 |
