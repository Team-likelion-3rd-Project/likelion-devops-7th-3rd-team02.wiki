> 2차 프로젝트 기준 ERD입니다. 3차에서 변경되는 테이블은 이 문서 아래쪽 형식(테이블별 표, 마이그레이션 버전)으로 추가합니다.

### 작업 내용

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DevFlow 2차 프로젝트 ERD 초안</h1><h2>1. ERD 설계 범위</h2><p>2차 프로젝트에서는 Kubernetes 기반 배포 환경을 검증할 수 있는 최소 애플리케이션 기능만 구현한다.</p><p>ERD는 다음 기능을 지원하도록 구성한다.</p><ul><li><p>회원가입 및 로그인</p></li><li><p>프로젝트 생성 및 조회</p></li><li><p>프로젝트 팀원 등록</p></li><li><p>업무 생성 및 조회</p></li><li><p>업무 담당자 지정</p></li><li><p>업무 상태 변경</p></li></ul><p>2차 프로젝트의 핵심 테이블은 다음 네 개로 구성한다.</p><ul><li><p><code inline="">users</code></p></li><li><p><code inline="">projects</code></p></li><li><p><code inline="">project_members</code></p></li><li><p><code inline="">tasks</code></p></li></ul><hr><h2>2. 테이블 관계</h2><pre><code class="language-mermaid">erDiagram
    USERS ||--o{ PROJECTS : creates
    USERS ||--o{ PROJECT_MEMBERS : participates
    PROJECTS ||--o{ PROJECT_MEMBERS : contains
    PROJECTS ||--o{ TASKS : contains
    USERS ||--o{ TASKS : creates
    USERS ||--o{ TASKS : assigned

    USERS {
        BIGINT id PK
        VARCHAR email UK
        VARCHAR password
        VARCHAR name
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    PROJECTS {
        BIGINT id PK
        VARCHAR name
        TEXT description
        BIGINT owner_id FK
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    PROJECT_MEMBERS {
        BIGINT id PK
        BIGINT project_id FK
        BIGINT user_id FK
        VARCHAR role
        TIMESTAMP joined_at
    }

    TASKS {
        BIGINT id PK
        BIGINT project_id FK
        BIGINT creator_id FK
        BIGINT assignee_id FK
        VARCHAR title
        TEXT content
        VARCHAR status
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
</code></pre><hr><h1>3. 테이블 상세</h1><h2>3.1 <code inline="">users</code></h2><p>회원 정보를 저장한다.</p>
컬럼 | 타입 | 제약조건 | 설명
-- | -- | -- | --
id | BIGINT | PK, Auto Increment | 사용자 식별자
email | VARCHAR(255) | NOT NULL, UNIQUE | 로그인 이메일
password | VARCHAR(255) | NOT NULL | 암호화된 비밀번호
name | VARCHAR(50) | NOT NULL | 사용자 이름
created_at | TIMESTAMP | NOT NULL | 가입 시간
updated_at | TIMESTAMP | NOT NULL | 정보 수정 시간

<h3>외래키</h3><pre><code class="language-text">tasks.project_id → projects.id
tasks.creator_id → users.id
tasks.assignee_id → users.id
</code></pre><h3>상태 값</h3><pre><code class="language-text">TODO
IN_PROGRESS
DONE
</code></pre><h3>규칙</h3><ul><li><p>업무는 반드시 하나의 프로젝트에 속한다.</p></li><li><p>업무 생성자는 해당 프로젝트의 팀원이어야 한다.</p></li><li><p>담당자는 해당 프로젝트에 등록된 팀원만 지정할 수 있다.</p></li><li><p>담당자를 지정하지 않은 업무도 생성할 수 있다.</p></li><li><p>업무 상태의 기본값은 <code inline="">TODO</code>이다.</p></li></ul><hr><h1>4. 주요 관계</h1><h2>사용자와 프로젝트</h2><p>사용자 한 명은 여러 프로젝트를 생성할 수 있다.</p><pre><code class="language-text">users 1 : N projects
</code></pre><h2>사용자와 프로젝트 참여</h2><p>사용자와 프로젝트는 다대다 관계이다.</p><pre><code class="language-text">users N : M projects
</code></pre><p>이를 <code inline="">project_members</code> 중간 테이블로 관리한다.</p><h2>프로젝트와 업무</h2><p>하나의 프로젝트에는 여러 업무가 존재할 수 있다.</p><pre><code class="language-text">projects 1 : N tasks
</code></pre><h2>사용자와 업무</h2><p>하나의 사용자는 여러 업무를 생성하거나 담당할 수 있다.</p><pre><code class="language-text">users 1 : N tasks
</code></pre><hr><h1>5. 주요 제약조건</h1><pre><code class="language-sql">UNIQUE (users.email)

UNIQUE (
    project_members.project_id,
    project_members.user_id
)
</code></pre><p>추가로 애플리케이션 로직에서 다음 사항을 검증한다.</p><ul><li><p>프로젝트에 참여하지 않은 사용자는 해당 프로젝트를 조회할 수 없다.</p></li><li><p>프로젝트 팀원만 업무를 생성할 수 있다.</p></li><li><p>프로젝트 팀원만 업무 담당자로 지정할 수 있다.</p></li><li><p>프로젝트 소유자만 새로운 팀원을 등록할 수 있다.</p></li><li><p>프로젝트 소유자 또는 업무 생성자만 업무를 삭제할 수 있다.</p></li></ul><hr><h1>6. 삭제 정책 초안</h1><h2>사용자 삭제</h2><p>2차 프로젝트에서는 실제 회원 탈퇴 기능을 구현하지 않는다.</p><p>향후 탈퇴 기능 추가 시 데이터를 바로 삭제하기보다 다음 방식을 고려한다.</p><pre><code class="language-text">users.deleted_at
users.status
</code></pre><h2>프로젝트 삭제</h2><p>프로젝트 삭제 시 관련 데이터를 함께 삭제할 수 있다.</p><pre><code class="language-text">projects
├── project_members
└── tasks
</code></pre><p>외래키에 다음 정책을 고려한다.</p><pre><code class="language-sql">ON DELETE CASCADE
</code></pre><h2>담당자 삭제 또는 제외</h2><p>팀원이 프로젝트에서 제외되더라도 기존 업무 이력 보존을 위해 <code inline="">assignee_id</code>는 <code inline="">NULL</code>로 변경하는 방식을 고려한다.</p><pre><code class="language-sql">ON DELETE SET NULL
</code></pre><hr><h1>7. Spring Boot Entity 구성 예시</h1><pre><code class="language-text">User
Project
ProjectMember
Task
</code></pre><p>Enum은 다음과 같이 구성한다.</p><pre><code class="language-text">ProjectRole
├── OWNER
└── MEMBER

TaskStatus
├── TODO
├── IN_PROGRESS
└── DONE
</code></pre><p>각 Entity는 공통 생성·수정 시간을 관리하기 위해 다음 공통 클래스를 사용할 수 있다.</p><pre><code class="language-text">BaseTimeEntity
├── createdAt
└── updatedAt
</code></pre><hr><h1>8. 2차 프로젝트에서 DB에 저장하지 않는 정보</h1><p>다음 정보는 2차 프로젝트에서는 데이터베이스에 저장하지 않는다.</p><ul><li><p>Kubernetes Pod 상태</p></li><li><p>Deployment Replica 상태</p></li><li><p>CPU 및 메모리 사용량</p></li><li><p>Health Check 실시간 결과</p></li><li><p>Grafana 메트릭</p></li><li><p>GitLab Pipeline 실행 이력</p></li><li><p>배포 이력</p></li><li><p>Docker 이미지 이력</p></li></ul><p>이 정보는 Kubernetes, Prometheus, Grafana 및 Health API를 통해 실시간으로 확인한다.</p><hr><h1>9. 3차 프로젝트 확장 예정 테이블</h1><p>3차 프로젝트에서는 다음 테이블을 추가할 수 있다.</p><pre><code class="language-text">pipeline_histories
deployment_histories
service_status_histories
task_comments
task_attachments
notifications
project_integrations
</code></pre><h2>예상 구조</h2><h3><code inline="">pipeline_histories</code></h3><ul><li><p>GitLab Pipeline ID</p></li><li><p>상태</p></li><li><p>브랜치</p></li><li><p>Commit SHA</p></li><li><p>실행 시간</p></li><li><p>Pipeline URL</p></li></ul><h3><code inline="">deployment_histories</code></h3><ul><li><p>배포 버전</p></li><li><p>Docker 이미지</p></li><li><p>배포 환경</p></li><li><p>배포 상태</p></li><li><p>배포 시작 및 종료 시간</p></li></ul><h3><code inline="">project_integrations</code></h3><ul><li><p>GitLab 프로젝트 ID</p></li><li><p>Kubernetes Namespace</p></li><li><p>Deployment 이름</p></li><li><p>서비스 URL</p></li></ul><h3><code inline="">task_comments</code></h3><ul><li><p>업무 댓글</p></li><li><p>작성자</p></li><li><p>작성 시간</p></li></ul><h3><code inline="">task_attachments</code></h3><ul><li><p>업무 첨부파일</p></li><li><p>파일 이름</p></li><li><p>파일 경로</p></li><li><p>업로드 사용자</p></li></ul><hr><h1>10. 최종 ERD 요약</h1><p>2차 프로젝트 ERD는 다음 네 개의 핵심 테이블로 구성한다.</p><pre><code class="language-text">users
  │
  ├── projects
  │       │
  │       ├── project_members
  │       └── tasks
  │
  ├── project_members
  └── tasks
</code></pre><p>2차 프로젝트에서는 애플리케이션 기능을 최소화하고 Kubernetes 배포와 운영 검증에 집중하기 위해 ERD를 단순하게 유지한다.</p><p>GitLab Pipeline, Kubernetes 상태, 배포 이력 등 DevOps 관련 데이터 저장 기능은 3차 프로젝트에서 별도의 테이블로 확장한다.</p></body></html><!--EndFragment-->
</body>
</html>

### 대상 문서

Wiki - ERD

### 세부 작업

_No response_

---

## 마이그레이션
| 버전 | 내용 |
|------|------|
| {{V1}} | {{내용}} |
