# ERD

| 항목 | 내용 |
|------|------|
| DBMS | PostgreSQL 17 (로컬 `backend/docker-compose.yml`), 클라우드는 Amazon RDS for PostgreSQL |
| ORM | Spring Data JPA (Hibernate) |
| 스키마 관리 | **Flyway V1~V8** (`backend/src/main/resources/db/migration`), 모든 프로필 `ddl-auto: validate` |
| 시간대 | `hibernate.jdbc.time_zone: Asia/Seoul` |

> **문서 기준 (최종, 2026-11-12)**
> - 테이블 13개(사용자·프로젝트·업무 4 + 3차 9)는 `develop` `f9e5be2`의 Flyway V1~V8 기준입니다.
> - 1~2장은 2차부터 있던 테이블, **4장은 3차에 추가한 테이블의 최종 구조**입니다. 설계 단계에서 검토했다가 만들지 않은 테이블은 4.8에 정리했습니다.
> - 2차 프로젝트의 ERD 초안은 [2차 ERD](2차-ERD)에 그대로 보존했습니다.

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

### 3차 추가 (✅ V3~V8)

```mermaid
erDiagram
    PROJECTS ||--o{ DEPLOYMENTS : "records"
    PROJECTS ||--o{ INCIDENTS : "has"
    USERS |o--o{ INCIDENTS : "assigned"
    PROJECTS ||--o| PROJECT_INTEGRATIONS : "connects"
    USERS ||--o{ USER_IDENTITIES : "links"
    USERS ||--o{ OAUTH_LOGIN_CODES : "issues"
    PROJECTS ||--o{ PROJECT_CLOUD_ENVIRONMENTS : "connects"
    PROJECTS ||--o{ PROJECT_WEBHOOK_TOKENS : "issues"
    TASKS ||--o{ TASK_ATTACHMENTS : "has"
    USERS ||--o{ TASK_ATTACHMENTS : "uploads"

    DEPLOYMENTS {
        bigint id PK
        bigint project_id FK
        varchar_30 environment
        varchar_30 service
        varchar_40 commit_sha
        varchar_100 image_tag
        varchar_100 image_digest
        varchar_20 status "IN_PROGRESS|SUCCESS|FAILED"
        bigint pipeline_id
        timestamp deployed_at
    }
    INCIDENTS {
        bigint id PK
        bigint project_id FK
        varchar_30 environment
        varchar_200 title
        varchar_20 status "OPEN|ACKNOWLEDGED|RESOLVED"
        varchar_20 severity "CRITICAL|WARNING|INFO"
        varchar_255 fingerprint "해결 전 부분 UNIQUE"
        bigint assignee_id FK "NULL"
        boolean firing
        timestamp firing_ended_at
        timestamp occurred_at
        timestamp resolved_at
    }
    PROJECT_INTEGRATIONS {
        bigint id PK
        bigint project_id FK
        varchar_20 provider "GITHUB"
        varchar_200 external_path "owner/repo"
    }
    USER_IDENTITIES {
        bigint id PK
        bigint user_id FK
        varchar_20 provider "GITHUB|GOOGLE"
        varchar_100 provider_user_id
        varchar_100 provider_login
    }
    OAUTH_LOGIN_CODES {
        varchar_64 code_hash PK
        bigint user_id FK
        timestamp expires_at
    }
    PROJECT_CLOUD_ENVIRONMENTS {
        bigint id PK
        bigint project_id FK
        varchar_30 name "UNIQUE per project"
        boolean is_default
        varchar_300 prometheus_url
        varchar_1000 prometheus_token_enc "AES-GCM"
        varchar_63 k8s_namespace
        varchar_200 aws_role_arn
        varchar_64 aws_external_id
    }
    PROJECT_WEBHOOK_TOKENS {
        bigint id PK
        bigint project_id FK
        varchar_20 type "DEPLOYMENT|ALERTMANAGER"
        varchar_64 token_hash UK "SHA-256"
        timestamp last_used_at
    }
    TASK_ATTACHMENTS {
        bigint id PK
        bigint task_id FK "ON DELETE CASCADE"
        bigint project_id FK
        bigint uploader_id FK
        varchar_255 original_name
        bigint size_bytes
        varchar_300 storage_key UK
    }
```

> CI/CD 파이프라인, Kubernetes 상태, 모니터링 지표, RDS·로드밸런서 상태는 **DB에 저장하지 않고** GitHub Actions·Prometheus·AWS를 조회해 응답합니다(짧은 캐시). **배포 이력과 장애만** Webhook으로 받은 기록을 저장합니다.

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

- JPA `cascade`는 쓰지 않습니다. DB `ON DELETE CASCADE`는 `task_attachments.task_id` 하나뿐입니다(업무 삭제 시 첨부 메타데이터 정리).
- 연관관계는 모두 `@ManyToOne(fetch = LAZY)` 단방향입니다(`Project`에 `tasks`, `members` 컬렉션 없음).
- Enum은 문자열(`EnumType.STRING`)로 저장합니다. Hibernate가 스키마를 만들면 허용 값 CHECK 제약이 함께 생성됩니다.

### 인덱스

| 테이블 | 인덱스 | 용도 | 상태 |
|--------|--------|------|------|
| users | `uk_users_email` (email) | 로그인, 중복 가입 확인 | ✅ |
| project_members | `uk_project_members_project_user` (project_id, user_id) | 팀원 여부 확인(모든 권한 확인에서 사용) | ✅ |
| project_members | (user_id) | 내 프로젝트 목록 | ✅ V2 |
| tasks | (project_id, updated_at), (project_id, created_at) | 프로젝트별 업무 목록·정렬 | ✅ V2 |
| tasks | (project_id, status), (project_id, assignee_id) | 3차 검색·필터 | ✅ V2 |
| deployments | (project_id, deployed_at DESC) | 배포 이력 | ✅ V3 |
| incidents | (project_id, status, occurred_at DESC), (project_id, environment, status), (status, firing, firing_ended_at) | 장애 목록·환경별 집계·자동 해결 | ✅ V4·V5 |
| task_attachments | (task_id, id) | 업무별 첨부 목록 | ✅ V8 |

> PostgreSQL은 FK 컬럼에 인덱스를 자동으로 만들지 않으므로, 조회에 쓰는 FK 컬럼에는 직접 추가합니다.

---

## 3. 삭제 정책 (최종)

JPA `cascade` 대신 **서비스에서 한 트랜잭션 안에 명시적으로 삭제**합니다. 어떤 데이터가 지워지는지 코드에서 바로 보이게 하기 위해서입니다.

| 삭제 대상 | 처리 | 상태 |
|-----------|------|------|
| 업무 삭제 (OWNER·담당자, T7) | 첨부파일 저장소 파일 삭제(S3·로컬) → `task_attachments`(CASCADE) → `tasks` | ✅ PR #33, #62 |
| 첨부 삭제 (올린 사람·OWNER, A4) | 저장소 파일 → `task_attachments` 행 | ✅ PR #62 |
| 프로젝트 삭제, 팀원 제거, 회원 탈퇴 | API를 만들지 않음 (3차 범위 제외) | ⛔ |

---

## 4. 3차 추가 테이블 (최종)

| 테이블 | 버전 | 용도 | 주요 제약 |
|--------|------|------|-----------|
| `deployments` | V3 | 배포 이력 (Argo CD PostSync·CI Webhook) | UNIQUE(`project_id`, `pipeline_id`, `service`). `pipeline_id`가 없으면 같은 환경·서비스의 최근 기록과 커밋·digest/태그를 비교해 중복 방지(PR #64) |
| `incidents` | V4·V5 | Alertmanager 장애 | `fingerprint`는 해결 전(`status <> 'RESOLVED'`)에만 UNIQUE → 같은 알림이 다시 울리면 새 장애. `firing_ended_at` 후 30분 지나면 자동 해결 |
| `project_integrations` | V5 | GitHub 저장소 연결 (C1 조회용) | UNIQUE(`project_id`, `provider`), `provider`는 `GITHUB`만. 토큰은 저장하지 않음(서버 `GITHUB_TOKEN`) |
| `user_identities` | V6 | 소셜 로그인 계정 연결 | UNIQUE(`provider`, `provider_user_id`), UNIQUE(`user_id`, `provider`). `users.password`는 NULL 허용(소셜 전용 계정) |
| `oauth_login_codes` | V6 | 소셜 로그인 1회용 code (60초) | PK `code_hash`(SHA-256), 원문 저장 안 함 |
| `project_cloud_environments` | V7 | 프로젝트별 환경 (Prometheus·Kubernetes·AWS) | UNIQUE(`project_id`, `name`). Prometheus 토큰은 `DEVFLOW_ENCRYPTION_KEY`로 AES-GCM 암호화, AWS는 역할 ARN과 프로젝트별 `aws_external_id`만 저장(접근 키 없음) |
| `project_webhook_tokens` | V7 | 배포·Alertmanager Webhook 토큰 | 타입(`DEPLOYMENT`·`ALERTMANAGER`)별 하나, `token_hash`(SHA-256) UNIQUE. 원문(`dfw_…`)은 발급 응답에서 한 번만 보여 줌 |
| `task_attachments` | V8 | 업무 첨부파일 메타데이터 | `task_id` ON DELETE CASCADE, `storage_key`(`projects/{pid}/tasks/{tid}/{uuid}`) UNIQUE. 파일 본문은 S3·로컬 저장소 |

### 4.8 검토했지만 만들지 않은 테이블
| 테이블 | 이유 |
|--------|------|
| `external_task_links`, `webhook_deliveries` | GitHub 이슈·PR 연동(G3~G5) 범위 제외 (2026-10-14). 업무의 `issue`·`pullRequest`는 `null` |
| `refresh_tokens` | 토큰 갱신 API를 만들지 않음 |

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

3차에서 **Flyway를 도입**해 모든 환경(로컬 compose, 온프렘, AWS RDS)이 같은 마이그레이션으로 스키마를 만듭니다. 앱이 시작될 때 아직 적용하지 않은 버전을 순서대로 적용하고, 엔티티와 스키마가 다르면 `validate`에서 시작을 멈춥니다. 온프렘·AWS 모두 V1~V8 적용을 확인했습니다(온프렘 백업 복원 검증 포함).

| 버전 | 내용 | 시점 |
|------|------|------|
| V1 | 현재 스키마 기준선: `users`, `projects`, `project_members`, `tasks` + UNIQUE·CHECK 제약 | ✅ PR #19 |
| V2 | 조회 인덱스: `project_members(user_id)`, `tasks(project_id, updated_at)`, `tasks(project_id, created_at)`, `tasks(project_id, status)`, `tasks(project_id, assignee_id)` | ✅ PR #19 |
| V3 | `deployments` (+ `image_digest`) | ✅ PR #23 |
| V4 | `incidents` (+ `firing_ended_at`, 해결 전 같은 알림 부분 UNIQUE) | ✅ PR #23 |
| V5 | `incidents.environment` + `project_integrations`(GITHUB만, 토큰 없음) | ✅ PR #24 |
| V6 | `user_identities`(+ UNIQUE(`user_id`, `provider`)), `oauth_login_codes`, `users.password` NULL 허용 | ✅ PR #27 |
| V7 | `project_cloud_environments`, `project_webhook_tokens` (프로젝트별 클라우드 연결, [Backend-API-구현-목록](Backend-API-구현-목록) 14장) | ✅ PR #31 |
| V8 | `task_attachments` (업무 첨부파일 메타데이터, `task_id` ON DELETE CASCADE, `storage_key` UNIQUE, [Backend-API-구현-목록](Backend-API-구현-목록) 15장) | ✅ PR #62 |
| — | ~~`external_task_links`, `webhook_deliveries`~~ | ⛔ GitHub 이슈·PR 연동(G3~G5) 범위 제외 (2026-10-14) |
| — | `refresh_tokens` | ⛔ 범위 제외 |

> 2026-10-15: 이슈·PR 연동 테이블을 만들지 않기로 해서 번호를 당겼습니다(V3 배포, V4 장애). 파이프라인(C1)이 GitHub Actions를 조회하려면 저장소를 알아야 해서 `project_integrations`는 최소 형태로 V5에 넣었고, 소셜 로그인은 V6입니다. Flyway는 번호 순서대로 적용하므로 이미 적용된 번호 사이에 새 번호를 끼워 넣지 않습니다.

- Flyway 도입 후 `local` 프로필도 `ddl-auto: validate`로 바꿔 모든 환경이 같은 방식으로 스키마를 만듭니다. (✅ PR #19)
- 기존 dev DB에는 `baselineOnMigrate`로 V1을 기준선으로 등록합니다.
- 하위 호환 원칙(마일스톤 M5 BE5): 컬럼 삭제·이름 변경은 "추가 → 코드 전환 → 삭제" 두 단계 배포로 나눠 롤링 배포 중 오류를 막습니다.

---

## 변경 이력

| 날짜 | 내용 | 작성 |
|------|------|------|
| 2026-11-12 | **최종 갱신**: 문서 기준을 Flyway V1~V8로, 3차 ERD를 실제 테이블 8개로 교체(설계안 삭제), 인덱스 ✅, 삭제 정책을 구현 결과로, 4장 최종 테이블 표와 만들지 않은 테이블(4.8) | 김석현 |
| 2026-10-14 | 소셜 로그인 1회용 code 저장용 `oauth_login_codes` 추가 | 김석현 |
| 2026-10-14 | 화면 시안 대조 반영: `deployments`, `user_identities` 추가, `incidents`에 요약·지표·`firing` 컬럼 추가, 마이그레이션 V4~V7 갱신 | 김석현 |
| 2026-10-12 | 3차 최초 작성: 현재 스키마를 `develop`(`858bdad`) 엔티티 기준으로 정리, 3차 추가 테이블 설계안과 마이그레이션 계획 추가. 2차 ERD는 [2차 ERD](2차-ERD)로 이동 | 김석현 |
