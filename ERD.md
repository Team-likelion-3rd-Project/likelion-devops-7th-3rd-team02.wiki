# ERD

| 항목 | 내용 |
|------|------|
| DBMS | PostgreSQL 17 (로컬 `backend/docker-compose.yml`), 클라우드는 Amazon RDS for PostgreSQL |
| ORM | Spring Data JPA (Hibernate) |
| 스키마 관리 | 현재 `local` 프로필은 `ddl-auto: update`, `dev`/`prod`는 `ddl-auto: validate` (마이그레이션 도구 없음 → 3장 계획) |
| 시간대 | `hibernate.jdbc.time_zone: Asia/Seoul` |

> **문서 기준**
> - 1~2장(현재 스키마)은 `develop` 브랜치(`858bdad`)의 JPA 엔티티를 기준으로 작성했습니다. (`backend/src/main/java/com/devflow/**/entity`)
> - 4장(3차 추가 테이블)은 2차 레포 Issue #147 `[DOCS] 3차 기획 논의`와 3차 Frontend 화면설계서를 바탕으로 한 **설계안**입니다.
> - 2차 프로젝트의 ERD 초안은 [2차 ERD](2차-ERD)에 그대로 보존했습니다. 실제 구현과 다른 부분은 5장에 정리했습니다.

---

## ERD (개념)

### 현재 구현 (✅)

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : "owns (owner_id)"
    USERS ||--o{ PROJECT_MEMBERS : "joins (user_id)"
    PROJECTS ||--o{ PROJECT_MEMBERS : "has (project_id)"
    PROJECTS ||--o{ TASKS : "has (project_id)"
    USERS |o--o{ TASKS : "assigned (assignee_id)"

    USERS {
        bigint id PK
        varchar_255 email UK "NOT NULL"
        varchar_255 password "NOT NULL, BCrypt"
        varchar_50 name "NOT NULL"
        timestamp created_at "NOT NULL"
        timestamp updated_at "NOT NULL"
    }
    PROJECTS {
        bigint id PK
        varchar_100 name "NOT NULL"
        varchar_500 description
        bigint owner_id FK "NOT NULL"
        timestamp created_at "NOT NULL"
        timestamp updated_at "NOT NULL"
    }
    PROJECT_MEMBERS {
        bigint id PK
        bigint project_id FK "NOT NULL"
        bigint user_id FK "NOT NULL"
        varchar_20 role "NOT NULL, OWNER|MEMBER"
        timestamp created_at "NOT NULL"
        timestamp updated_at "NOT NULL"
    }
    TASKS {
        bigint id PK
        varchar_100 title "NOT NULL"
        varchar_1000 description
        varchar_20 status "NOT NULL, TODO|IN_PROGRESS|DONE"
        bigint project_id FK "NOT NULL"
        bigint assignee_id FK "NULL"
        timestamp created_at "NOT NULL"
        timestamp updated_at "NOT NULL"
    }
```

### 3차 추가 (설계안)

```mermaid
erDiagram
    PROJECTS ||--o{ PROJECT_INTEGRATIONS : "connects"
    TASKS ||--o{ EXTERNAL_TASK_LINKS : "links"
    PROJECTS ||--o{ INCIDENTS : "has"
    USERS |o--o{ INCIDENTS : "assigned"
    USERS ||--o{ REFRESH_TOKENS : "issues"
    PROJECTS ||--o{ DEPLOYMENTS : "records"
    USERS ||--o{ USER_IDENTITIES : "links"

    PROJECT_INTEGRATIONS {
        bigint id PK
        bigint project_id FK
        varchar_20 provider "GITHUB|GITLAB"
        varchar_255 external_path "owner/repo, group/project"
        varchar_100 external_id "GitLab project id 등"
        varchar_500 web_url
        timestamp created_at
        timestamp updated_at
    }
    EXTERNAL_TASK_LINKS {
        bigint id PK
        bigint task_id FK
        varchar_20 provider "GITHUB"
        varchar_20 link_type "ISSUE|PULL_REQUEST"
        integer external_number "이슈/PR 번호"
        varchar_500 external_url
        varchar_20 external_state "OPEN|CLOSED|MERGED"
        timestamp created_at
        timestamp updated_at
    }
    INCIDENTS {
        bigint id PK
        bigint project_id FK
        varchar_200 title
        varchar_20 status "OPEN|ACKNOWLEDGED|RESOLVED"
        varchar_20 severity "CRITICAL|WARNING|INFO"
        varchar_30 source "ALERTMANAGER"
        varchar_255 fingerprint UK "Alertmanager 중복 방지"
        bigint assignee_id FK "NULL"
        varchar_300 summary
        double metric_current_value
        double metric_threshold
        boolean firing
        timestamp occurred_at
        timestamp acknowledged_at
        timestamp resolved_at
        timestamp created_at
        timestamp updated_at
    }
    WEBHOOK_DELIVERIES {
        bigint id PK
        varchar_20 provider "GITHUB"
        varchar_100 delivery_id UK
        varchar_50 event_type
        timestamp received_at
    }
    DEPLOYMENTS {
        bigint id PK
        bigint project_id FK
        varchar_30 environment
        varchar_30 service
        varchar_40 commit_sha
        varchar_300 commit_message
        varchar_100 image_tag
        integer revision
        varchar_20 status "IN_PROGRESS|SUCCESS|FAILED"
        bigint pipeline_id
        timestamp deployed_at
    }
    USER_IDENTITIES {
        bigint id PK
        bigint user_id FK
        varchar_20 provider "GITHUB|GOOGLE"
        varchar_100 provider_user_id
        varchar_100 provider_login
    }
    REFRESH_TOKENS {
        bigint id PK
        bigint user_id FK
        varchar_255 token_hash UK
        timestamp expires_at
        timestamp revoked_at
        timestamp created_at
    }
```

> CI/CD 파이프라인, Kubernetes 상태, 모니터링 지표는 **DB에 저장하지 않고** GitLab(또는 GitHub Actions)·Kubernetes·Prometheus API를 조회해 응답합니다. **배포 이력은 CI가 보낸 기록을 `deployments`에 저장**합니다(4.5).

---

## 1. 테이블 상세 (현재 구현)

모든 테이블은 `BaseTimeEntity`를 상속해 `created_at`, `updated_at`을 JPA Auditing으로 자동 기록합니다(`@EnableJpaAuditing`). PK는 모두 `bigint` IDENTITY(자동 증가)입니다.

### 테이블: `users`
엔티티: `user/entity/User.java`

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK, IDENTITY |
| email | varchar(255) | NOT NULL, UNIQUE (`uk_users_email`) |
| password | varchar(255) | NOT NULL, BCrypt 해시 |
| name | varchar(50) | NOT NULL |
| created_at | timestamp(6) | NOT NULL, 수정 불가 |
| updated_at | timestamp(6) | NOT NULL |

### 테이블: `projects`
엔티티: `project/entity/Project.java`

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK, IDENTITY |
| name | varchar(100) | NOT NULL |
| description | varchar(500) | NULL 허용 |
| owner_id | bigint | NOT NULL, FK → `users.id` (프로젝트 생성자) |
| created_at | timestamp(6) | NOT NULL |
| updated_at | timestamp(6) | NOT NULL |

### 테이블: `project_members`
엔티티: `member/entity/ProjectMember.java`

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK, IDENTITY (API의 `memberId`) |
| project_id | bigint | NOT NULL, FK → `projects.id` |
| user_id | bigint | NOT NULL, FK → `users.id` |
| role | varchar(20) | NOT NULL, `OWNER` / `MEMBER` (`member/type/ProjectRole.java`) |
| created_at | timestamp(6) | NOT NULL (팀원 등록 시각) |
| updated_at | timestamp(6) | NOT NULL |

- UNIQUE (`project_id`, `user_id`) — `uk_project_members_project_user`: 같은 사용자를 한 프로젝트에 두 번 등록할 수 없음
- 프로젝트를 만들면 생성자가 `OWNER`로 자동 등록되고, 이후 등록되는 사용자는 `MEMBER`

### 테이블: `tasks`
엔티티: `task/entity/Task.java`

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK, IDENTITY |
| title | varchar(100) | NOT NULL |
| description | varchar(1000) | NULL 허용 |
| status | varchar(20) | NOT NULL, `TODO` / `IN_PROGRESS` / `DONE` (`task/type/TaskStatus.java`), 생성 시 `TODO` |
| project_id | bigint | NOT NULL, FK → `projects.id` |
| assignee_id | bigint | NULL 허용, FK → `users.id` (담당자) |
| created_at | timestamp(6) | NOT NULL |
| updated_at | timestamp(6) | NOT NULL |

- 목록 조회는 `created_at DESC` (`TaskRepository.findAllByProjectIdOrderByCreatedAtDesc`)
- 작성자 컬럼은 없습니다.

---

## 2. 관계와 제약

| 관계 | 카디널리티 | FK | 삭제 시 동작 (현재) |
|------|-----------|----|---------------------|
| users → projects (소유) | 1 : N | `projects.owner_id` NOT NULL | 제약 위반 (참조 중이면 삭제 불가) |
| users ↔ projects (참여) | N : M, `project_members`로 연결 | `project_members.user_id`, `project_id` | 제약 위반 |
| projects → tasks | 1 : N | `tasks.project_id` NOT NULL | 제약 위반 |
| users → tasks (담당) | 1 : N, 선택 | `tasks.assignee_id` NULL | 제약 위반 |

- 엔티티에 JPA `cascade`, DB에 `ON DELETE` 설정이 모두 없습니다. 현재는 삭제 API가 없어 문제가 없지만, 3차 삭제 API를 만들 때 3장 정책을 따라야 합니다.
- 연관관계는 모두 `@ManyToOne(fetch = LAZY)` 단방향입니다(`Project`에 `tasks`, `members` 컬렉션 없음).
- Enum은 문자열(`EnumType.STRING`)로 저장합니다. Hibernate가 스키마를 만들면 허용 값 CHECK 제약이 함께 생성됩니다.

### 인덱스

| 테이블 | 인덱스 | 용도 | 상태 |
|--------|--------|------|------|
| users | `uk_users_email` (email) | 로그인, 중복 가입 확인 | ✅ |
| project_members | `uk_project_members_project_user` (project_id, user_id) | 팀원 여부 확인(모든 권한 확인에서 사용) | ✅ |
| project_members | (user_id) | 내 프로젝트 목록 | 3차 추가 권장 |
| tasks | (project_id, created_at) | 프로젝트별 업무 목록 | 3차 추가 권장 |
| tasks | (project_id, status), (project_id, assignee_id) | 3차 검색·필터 | 3차 추가 권장 |

> PostgreSQL은 FK 컬럼에 인덱스를 자동으로 만들지 않으므로, 조회에 쓰는 FK 컬럼에는 직접 추가합니다.

---

## 3. 삭제 정책 (3차 P0 삭제 API 대비)

JPA `cascade` 대신 **서비스에서 한 트랜잭션 안에 명시적으로 삭제**하는 방식을 제안합니다. 어떤 데이터가 지워지는지 코드에서 바로 보이고, 실수로 연쇄 삭제되는 것을 막을 수 있습니다.

| 삭제 대상 | 처리 순서 |
|-----------|-----------|
| 프로젝트 삭제 (OWNER) | `external_task_links` → `tasks` → `incidents` → `project_integrations` → `project_members` → `projects` |
| 업무 삭제 | `external_task_links` → `tasks` |
| 팀원 제거 (OWNER 제외) | 해당 사용자가 담당인 `tasks.assignee_id`, `incidents.assignee_id`를 `NULL`로 변경 → `project_members` 삭제 |
| 회원 탈퇴 | 3차 범위 아님 |

---

## 4. 3차 추가 테이블 (설계안)

### 4.1 테이블: `project_integrations` ✅ (V5, 최소 형태)
프로젝트와 GitHub 저장소 연결 정보입니다. (Backend-API-구현-목록 G1·G2, C1)

> **구현(PR #24)**: `id`, `project_id`, `provider`(`GITHUB`만, CHECK), `external_path` varchar(200)(`owner/repo`), `created_at`, `updated_at`, UNIQUE(`project_id`, `provider`). 아래 설계안의 `external_id`, `web_url`, GitLab 행은 만들지 않았습니다(3차 CI는 GitHub Actions). 아래 표는 처음 설계안입니다.

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK |
| project_id | bigint | NOT NULL, FK → `projects.id` |
| provider | varchar(20) | NOT NULL, `GITHUB` / `GITLAB` |
| external_path | varchar(255) | NOT NULL, GitHub `owner/repo`, GitLab `group/project` |
| external_id | varchar(100) | NULL, GitLab 프로젝트 ID 등 |
| web_url | varchar(500) | 원본 링크 |
| created_at, updated_at | timestamp(6) | |

- UNIQUE (`project_id`, `provider`): 프로젝트당 제공자별 연결 1개
- **토큰 컬럼 없음**: 접근 토큰은 서버 공용 Secret 사용을 제안합니다. 프로젝트별 토큰이 필요해지면 암호화한 값만 저장합니다(평문 저장 금지).

### 4.2 테이블: `external_task_links` 🟠
업무와 GitHub 이슈·PR의 연결 정보입니다. Task 테이블에 GitHub 전용 컬럼을 넣지 않고 별도 테이블로 분리해, 다른 외부 서비스도 같은 구조로 붙일 수 있게 합니다(Issue #147 4-5 `ExternalTaskLink`). 업무 응답의 `github` 필드(API 명세 6.2)는 이 테이블에서 만듭니다.

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK |
| task_id | bigint | NOT NULL, FK → `tasks.id` |
| provider | varchar(20) | NOT NULL, `GITHUB` |
| link_type | varchar(20) | NOT NULL, `ISSUE` / `PULL_REQUEST` |
| external_number | integer | NOT NULL, 이슈·PR 번호 |
| external_url | varchar(500) | NOT NULL |
| external_state | varchar(20) | `OPEN` / `CLOSED` / `MERGED` (Webhook으로 갱신) |
| created_at, updated_at | timestamp(6) | |

- UNIQUE (`task_id`, `link_type`, `external_number`)
- 같은 이슈를 두 번 업무로 만들지 않도록, 프로젝트 안에서 (이슈 번호) 중복을 서비스에서 확인합니다(409 `DUPLICATE_TASK_LINK`).

### 4.3 테이블: `incidents` 🟠
Alertmanager 알림으로 만들어지는 장애 기록입니다. (API 명세 8.8)

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK |
| project_id | bigint | NOT NULL, FK → `projects.id` |
| title | varchar(200) | NOT NULL, 알림 이름·요약 |
| status | varchar(20) | NOT NULL, `OPEN` / `ACKNOWLEDGED` / `RESOLVED` |
| severity | varchar(20) | NOT NULL, `CRITICAL` / `WARNING` / `INFO` |
| source | varchar(30) | NOT NULL, `ALERTMANAGER` |
| fingerprint | varchar(255) | Alertmanager 알림 fingerprint, 같은 알림 중복 생성 방지 |
| assignee_id | bigint | NULL, FK → `users.id` |
| summary | varchar(300) | NULL, 상세 설명 (시안 "p95 1.8초 (기준 1.0초)") |
| metric_name | varchar(100) | NULL, 예: `http_p95_response_time` |
| metric_current_value | double precision | NULL, 현재 값 |
| metric_threshold | double precision | NULL, 기준 값 |
| metric_unit | varchar(20) | NULL, 예: `s`, `%`, `count` |
| firing | boolean | NOT NULL, Alertmanager가 아직 알림 중이면 true (시안 "현재 안정화됨" = false) |
| firing_ended_at | timestamp(6) | NULL, 알림이 풀린 시각 (자동 해결 기준) ✅ V4 |
| environment | varchar(30) | NULL, 장애가 난 환경 `dev`/`production` (Alertmanager `devflow_env` 라벨, 없으면 Backend 현재 환경) ✅ V5 |
| occurred_at | timestamp(6) | NOT NULL, 알림 발생 시각 |
| acknowledged_at | timestamp(6) | NULL |
| resolved_at | timestamp(6) | NULL |
| created_at, updated_at | timestamp(6) | |

- 인덱스: (`project_id`, `status`, `occurred_at`) — 장애 목록·대시보드 배너
- UNIQUE (`project_id`, `fingerprint`)
- 자동 해결: `status=ACKNOWLEDGED`이고 `firing=false`로 30분 지나면 `RESOLVED` ([Backend API 구현 목록](Backend-API-구현-목록) I1~I3)

### 4.4 테이블: `webhook_deliveries` 🟠
GitHub Webhook 중복 처리 방지용입니다. (API 명세 8.2)

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK |
| provider | varchar(20) | NOT NULL, `GITHUB` |
| delivery_id | varchar(100) | NOT NULL, UNIQUE, `X-GitHub-Delivery` 값 |
| event_type | varchar(50) | `issues` / `pull_request` / `push` |
| received_at | timestamp(6) | NOT NULL |

- 보관 기간을 두고(예: 30일) 오래된 행은 정리합니다.

### 4.5 테이블: `deployments` 🟠
CI 배포 단계가 보낸 배포 기록입니다. ([Backend API 구현 목록](Backend-API-구현-목록) D1, D3) 온프레미스·AWS, GitLab·GitHub Actions 어느 쪽이든 같은 방식으로 쌓입니다.

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK |
| project_id | bigint | NOT NULL, FK → `projects.id` |
| environment | varchar(30) | NOT NULL, 예: `dev`, `production` |
| service | varchar(30) | NOT NULL, `backend` / `frontend` |
| commit_sha | varchar(40) | NOT NULL |
| commit_message | varchar(300) | NULL, 커밋 제목 한 줄 |
| image_tag | varchar(100) | NOT NULL |
| image_digest | varchar(100) | NULL, GitOps 배포(ON1)에서 기록하는 이미지 digest ✅ V3 |
| revision | integer | NULL, Kubernetes Deployment 리비전 |
| status | varchar(20) | NOT NULL, `IN_PROGRESS` / `SUCCESS` / `FAILED` |
| pipeline_id | bigint | NULL, CI 파이프라인 번호 |
| deployed_at | timestamp(6) | NOT NULL |
| created_at, updated_at | timestamp(6) | |

- UNIQUE (`project_id`, `pipeline_id`, `service`): 같은 파이프라인의 시작·완료 기록은 한 행을 갱신
- 인덱스: (`project_id`, `deployed_at` DESC) — 배포 이력·최근 배포

### 4.6 테이블: `user_identities` ✅ (V6)

> 구현(BE-D): 아래 설계에 더해 UNIQUE(`user_id`, `provider`)를 추가했습니다 — 한 사용자에게 같은 제공자 계정은 하나만, 다른 계정이 오면 `account_conflict`. `oauth_login_codes.code_hash`는 원문 code의 SHA-256(hex 64자).
GitHub·Google 소셜 로그인 연결 정보입니다. ([Backend API 구현 목록](Backend-API-구현-목록) X1~X3)

| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | bigint | PK |
| user_id | bigint | NOT NULL, FK → `users.id` |
| provider | varchar(20) | NOT NULL, `GITHUB` / `GOOGLE` |
| provider_user_id | varchar(100) | NOT NULL, 제공자의 사용자 ID |
| provider_login | varchar(100) | NULL, GitHub 아이디 (커밋·PR 작성자와 팀원 연결에 사용) |
| created_at, updated_at | timestamp(6) | |

- UNIQUE (`provider`, `provider_user_id`)
- 소셜 로그인만 쓰는 사용자를 위해 `users.password`를 **NULL 허용**으로 바꿉니다. 비밀번호가 없는 사용자의 이메일 로그인은 `INVALID_CREDENTIALS`로 처리합니다.
- OAuth 접근 토큰은 로그인에만 쓰고 저장하지 않습니다.

**`oauth_login_codes`** — 소셜 로그인 후 Frontend에 넘기는 1회용 code (60초, 1회 사용). Backend Pod가 여러 개여도 교환되도록 DB에 저장합니다.

| 컬럼 | 타입 | 비고 |
|------|------|------|
| code_hash | varchar(64) | PK, code 원문이 아닌 SHA-256 해시 |
| user_id | bigint | NOT NULL, FK → `users.id` |
| expires_at | timestamp(6) | NOT NULL, 발급 + 60초 |
| created_at | timestamp(6) | NOT NULL |

- 교환 성공 시 즉시 삭제, 만료된 행은 스케줄러가 정리

### 4.7 필요할 때 추가하는 테이블

| 테이블 | 추가 조건 | 우선순위 |
|--------|-----------|----------|
| `refresh_tokens` (user_id, token_hash, expires_at, revoked_at) | Refresh Token·로그아웃 구현 시. 토큰 원문이 아닌 해시만 저장 | ⚪ P3 |
| `environments` (project_id, name, label, prometheus_url, k8s_api_url) | 클라우드·환경 상태 기능(구현 목록 12장)을 프로젝트별로 설정해야 할 때. 처음에는 Backend 설정 파일로 시작 | 결정 시 |

---

## 5. 2차 ERD 초안과 다른 점

[2차 ERD](2차-ERD)는 구현 전 설계 초안입니다. 실제 구현은 다음과 같습니다.

| 항목 | 2차 ERD 초안 | 실제 구현 |
|------|--------------|-----------|
| `project_members` 등록 시각 | `joined_at` | `created_at`, `updated_at` (BaseTimeEntity) |
| `tasks` 작성자 | `created_by` (USERS creates TASKS) | 없음 |
| `tasks` 내용 | `content` | `description` (최대 1000자) |
| 공통 시간 컬럼 | 테이블마다 다름 | 모든 테이블에 `created_at`, `updated_at` |

---

## 마이그레이션

현재는 마이그레이션 도구 없이 `local`에서 Hibernate가 스키마를 만들고(`update`), `dev`/`prod`는 기존 스키마가 엔티티와 맞는지 검증만(`validate`) 합니다. 새 환경(온프레미스 VM, AWS RDS)을 만들 때마다 스키마를 손으로 맞춰야 하므로, **M3에서 Flyway를 도입**합니다(마일스톤 M3 BE3 "schema.sql → Flyway V1").

| 버전 | 내용 | 시점 |
|------|------|------|
| V1 | 현재 스키마 기준선: `users`, `projects`, `project_members`, `tasks` + UNIQUE·CHECK 제약 | ✅ PR #19 |
| V2 | 조회 인덱스: `project_members(user_id)`, `tasks(project_id, updated_at)`, `tasks(project_id, created_at)`, `tasks(project_id, status)`, `tasks(project_id, assignee_id)` | ✅ PR #19 |
| V3 | `deployments` (+ `image_digest`) | ✅ PR #23 |
| V4 | `incidents` (+ `firing_ended_at`, 해결 전 같은 알림 부분 UNIQUE) | ✅ PR #23 |
| V5 | `incidents.environment` + `project_integrations`(GITHUB만, 토큰 없음) | ✅ PR #24 |
| V6 | `user_identities`(+ UNIQUE(`user_id`, `provider`)), `oauth_login_codes`, `users.password` NULL 허용 | ✅ PR #27 |
| V7 | `project_cloud_environments`, `project_webhook_tokens` (프로젝트별 클라우드 연결, [Backend-API-구현-목록](Backend-API-구현-목록) 14장) | ✅ PR #31 |
| V8 | `task_attachments` (업무 첨부파일 메타데이터, `task_id` ON DELETE CASCADE, `storage_key` UNIQUE, [Backend-API-구현-목록](Backend-API-구현-목록) 15장) | ⏳ PR 대기 |
| — | ~~`external_task_links`, `webhook_deliveries`~~ | ⛔ GitHub 이슈·PR 연동(G3~G5) 범위 제외 (2026-10-14) |
| — | `refresh_tokens` | P3, 이번 범위 아님 |

> 2026-10-15: 이슈·PR 연동 테이블을 만들지 않기로 해서 번호를 당겼습니다(V3 배포, V4 장애). 파이프라인(C1)이 GitHub Actions를 조회하려면 저장소를 알아야 해서 `project_integrations`는 최소 형태로 V5에 넣었고, 소셜 로그인은 V6입니다. Flyway는 번호 순서대로 적용하므로 이미 적용된 번호 사이에 새 번호를 끼워 넣지 않습니다.

- Flyway 도입 후 `local` 프로필도 `ddl-auto: validate`로 바꿔 모든 환경이 같은 방식으로 스키마를 만듭니다. (✅ PR #19)
- 기존 dev DB에는 `baselineOnMigrate`로 V1을 기준선으로 등록합니다.
- 하위 호환 원칙(마일스톤 M5 BE5): 컬럼 삭제·이름 변경은 "추가 → 코드 전환 → 삭제" 두 단계 배포로 나눠 롤링 배포 중 오류를 막습니다.

---

## 변경 이력

| 날짜 | 내용 | 작성 |
|------|------|------|
| 2026-10-14 | 소셜 로그인 1회용 code 저장용 `oauth_login_codes` 추가 | 김석현 |
| 2026-10-14 | 화면 시안 대조 반영: `deployments`, `user_identities` 추가, `incidents`에 요약·지표·`firing` 컬럼 추가, 마이그레이션 V4~V7 갱신 | 김석현 |
| 2026-10-12 | 3차 최초 작성: 현재 스키마를 `develop`(`858bdad`) 엔티티 기준으로 정리, 3차 추가 테이블 설계안과 마이그레이션 계획 추가. 2차 ERD는 [2차 ERD](2차-ERD)로 이동 | 김석현 |
