### 작업 내용

# DevFlow 2차 프로젝트 API 명세서 초안

## 1. API 기본 정보

* Base URL: `/api`
* 요청/응답 형식: `application/json`
* 인증 방식: JWT Bearer Token
* 문자 인코딩: UTF-8
* 날짜 형식: ISO 8601

인증이 필요한 API는 다음 Header를 사용한다.

```http
Authorization: Bearer {accessToken}
```

---

# 2. 공통 응답 형식

## 성공 응답

```json
{
  "success": true,
  "message": "요청이 성공했습니다.",
  "data": {}
}
```

## 실패 응답

```json
{
  "success": false,
  "message": "오류 메시지",
  "code": "ERROR_CODE",
  "data": null
}
```

## 주요 오류 코드

* `INVALID_REQUEST`: 잘못된 요청
* `UNAUTHORIZED`: 인증 실패
* `FORBIDDEN`: 접근 권한 없음
* `USER_NOT_FOUND`: 사용자 없음
* `PROJECT_NOT_FOUND`: 프로젝트 없음
* `TASK_NOT_FOUND`: 업무 없음
* `DUPLICATE_EMAIL`: 이메일 중복
* `DUPLICATE_MEMBER`: 이미 등록된 프로젝트 팀원
* `INTERNAL_SERVER_ERROR`: 서버 내부 오류

---

# 3. 인증 API

## 3.1 회원가입

```http
POST /api/auth/signup
```

### Request

```json
{
  "email": "user@example.com",
  "password": "password123!",
  "name": "김석현"
}
```

### Response

```json
{
  "success": true,
  "message": "회원가입이 완료되었습니다.",
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "name": "김석현"
  }
}
```

### 검증 조건

* 이메일은 필수
* 이메일 형식 검증
* 이메일 중복 불가
* 비밀번호는 최소 8자
* 이름은 필수

---

## 3.2 로그인

```http
POST /api/auth/login
```

### Request

```json
{
  "email": "user@example.com",
  "password": "password123!"
}
```

### Response

```json
{
  "success": true,
  "message": "로그인에 성공했습니다.",
  "data": {
    "accessToken": "jwt-access-token",
    "tokenType": "Bearer",
    "user": {
      "userId": 1,
      "email": "user@example.com",
      "name": "김석현"
    }
  }
}
```

---

## 3.3 로그아웃

```http
POST /api/auth/logout
```

### 인증

필수

### Response

```json
{
  "success": true,
  "message": "로그아웃되었습니다.",
  "data": null
}
```

2차 프로젝트에서는 JWT를 클라이언트에서 삭제하는 방식으로 처리할 수 있다.

---

## 3.4 내 정보 조회

```http
GET /api/users/me
```

### 인증

필수

### Response

```json
{
  "success": true,
  "message": "사용자 정보를 조회했습니다.",
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "name": "김석현",
    "createdAt": "2026-08-10T09:00:00"
  }
}
```

---

# 4. 프로젝트 API

## 4.1 프로젝트 생성

```http
POST /api/projects
```

### 인증

필수

### Request

```json
{
  "name": "DevFlow",
  "description": "DevOps 통합 프로젝트 관리 시스템"
}
```

### Response

```json
{
  "success": true,
  "message": "프로젝트가 생성되었습니다.",
  "data": {
    "projectId": 1,
    "name": "DevFlow",
    "description": "DevOps 통합 프로젝트 관리 시스템",
    "owner": {
      "userId": 1,
      "name": "김석현"
    },
    "createdAt": "2026-08-10T10:00:00"
  }
}
```

### 처리 규칙

* 프로젝트 생성자는 자동으로 `OWNER` 역할로 등록
* 프로젝트 생성자도 `project_members`에 함께 저장

---

## 4.2 참여 프로젝트 목록 조회

```http
GET /api/projects
```

### 인증

필수

### Query Parameter

* `page`: 페이지 번호, 기본값 0
* `size`: 페이지 크기, 기본값 20

### Response

```json
{
  "success": true,
  "message": "프로젝트 목록을 조회했습니다.",
  "data": {
    "content": [
      {
        "projectId": 1,
        "name": "DevFlow",
        "description": "DevOps 통합 프로젝트 관리 시스템",
        "role": "OWNER",
        "memberCount": 4,
        "taskCount": 8
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  }
}
```

---

## 4.3 프로젝트 상세 조회

```http
GET /api/projects/{projectId}
```

### 인증

필수

### 접근 조건

해당 프로젝트 팀원만 조회 가능

### Response

```json
{
  "success": true,
  "message": "프로젝트를 조회했습니다.",
  "data": {
    "projectId": 1,
    "name": "DevFlow",
    "description": "DevOps 통합 프로젝트 관리 시스템",
    "owner": {
      "userId": 1,
      "name": "김석현"
    },
    "members": [
      {
        "userId": 1,
        "name": "김석현",
        "email": "user@example.com",
        "role": "OWNER"
      }
    ],
    "taskSummary": {
      "todo": 3,
      "inProgress": 2,
      "done": 3
    },
    "createdAt": "2026-08-10T10:00:00",
    "updatedAt": "2026-08-10T10:00:00"
  }
}
```

---

## 4.4 프로젝트 수정

```http
PATCH /api/projects/{projectId}
```

### 인증

필수

### 권한

프로젝트 `OWNER`

### Request

```json
{
  "name": "DevFlow Cloud",
  "description": "설명 수정"
}
```

### Response

```json
{
  "success": true,
  "message": "프로젝트가 수정되었습니다.",
  "data": {
    "projectId": 1,
    "name": "DevFlow Cloud",
    "description": "설명 수정",
    "updatedAt": "2026-08-11T09:00:00"
  }
}
```

2차 프로젝트 일정이 부족할 경우 선택 기능으로 처리한다.

---

## 4.5 프로젝트 삭제

```http
DELETE /api/projects/{projectId}
```

### 인증

필수

### 권한

프로젝트 `OWNER`

### Response

```json
{
  "success": true,
  "message": "프로젝트가 삭제되었습니다.",
  "data": null
}
```

2차 프로젝트 일정이 부족할 경우 선택 기능으로 처리한다.

---

# 5. 프로젝트 팀원 API

## 5.1 팀원 등록

```http
POST /api/projects/{projectId}/members
```

### 인증

필수

### 권한

프로젝트 `OWNER`

### Request

```json
{
  "email": "member@example.com"
}
```

### Response

```json
{
  "success": true,
  "message": "프로젝트 팀원이 등록되었습니다.",
  "data": {
    "projectMemberId": 2,
    "userId": 2,
    "email": "member@example.com",
    "name": "김민호",
    "role": "MEMBER",
    "joinedAt": "2026-08-11T10:00:00"
  }
}
```

### 처리 규칙

* 가입된 사용자만 등록 가능
* 동일 프로젝트에 중복 등록 불가
* 프로젝트 생성자는 `OWNER`
* 추가된 사용자는 `MEMBER`

---

## 5.2 프로젝트 팀원 목록 조회

```http
GET /api/projects/{projectId}/members
```

### 인증

필수

### 접근 조건

해당 프로젝트 팀원

### Response

```json
{
  "success": true,
  "message": "프로젝트 팀원 목록을 조회했습니다.",
  "data": [
    {
      "userId": 1,
      "email": "owner@example.com",
      "name": "김석현",
      "role": "OWNER"
    },
    {
      "userId": 2,
      "email": "member@example.com",
      "name": "김민호",
      "role": "MEMBER"
    }
  ]
}
```

---

## 5.3 프로젝트 팀원 삭제

```http
DELETE /api/projects/{projectId}/members/{userId}
```

### 인증

필수

### 권한

프로젝트 `OWNER`

### Response

```json
{
  "success": true,
  "message": "프로젝트 팀원이 삭제되었습니다.",
  "data": null
}
```

2차 프로젝트에서는 선택 기능으로 처리한다.

---

# 6. 업무 API

## 6.1 업무 생성

```http
POST /api/projects/{projectId}/tasks
```

### 인증

필수

### 접근 조건

해당 프로젝트 팀원

### Request

```json
{
  "title": "로그인 API 구현",
  "content": "JWT 기반 로그인 기능 구현",
  "assigneeId": 2
}
```

### Response

```json
{
  "success": true,
  "message": "업무가 생성되었습니다.",
  "data": {
    "taskId": 1,
    "projectId": 1,
    "title": "로그인 API 구현",
    "content": "JWT 기반 로그인 기능 구현",
    "status": "TODO",
    "creator": {
      "userId": 1,
      "name": "김석현"
    },
    "assignee": {
      "userId": 2,
      "name": "김민호"
    },
    "createdAt": "2026-08-12T09:00:00"
  }
}
```

### 처리 규칙

* 업무 생성자는 프로젝트 팀원이어야 함
* 담당자는 해당 프로젝트 팀원만 가능
* 담당자는 지정하지 않을 수 있음
* 생성 시 상태 기본값은 `TODO`

---

## 6.2 프로젝트 업무 목록 조회

```http
GET /api/projects/{projectId}/tasks
```

### 인증

필수

### Query Parameter

* `status`: `TODO`, `IN_PROGRESS`, `DONE`
* `assigneeId`: 담당자 식별자
* `page`: 페이지 번호
* `size`: 페이지 크기
* `sort`: 정렬 조건, 예: `createdAt,desc`

### 요청 예시

```http
GET /api/projects/1/tasks?status=TODO&assigneeId=2
```

### Response

```json
{
  "success": true,
  "message": "업무 목록을 조회했습니다.",
  "data": {
    "content": [
      {
        "taskId": 1,
        "title": "로그인 API 구현",
        "status": "TODO",
        "creatorName": "김석현",
        "assignee": {
          "userId": 2,
          "name": "김민호"
        },
        "createdAt": "2026-08-12T09:00:00",
        "updatedAt": "2026-08-12T09:00:00"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  }
}
```

---

## 6.3 업무 상세 조회

```http
GET /api/projects/{projectId}/tasks/{taskId}
```

### 인증

필수

### 접근 조건

해당 프로젝트 팀원

### Response

```json
{
  "success": true,
  "message": "업무를 조회했습니다.",
  "data": {
    "taskId": 1,
    "projectId": 1,
    "title": "로그인 API 구현",
    "content": "JWT 기반 로그인 기능 구현",
    "status": "TODO",
    "creator": {
      "userId": 1,
      "name": "김석현"
    },
    "assignee": {
      "userId": 2,
      "name": "김민호"
    },
    "createdAt": "2026-08-12T09:00:00",
    "updatedAt": "2026-08-12T09:00:00"
  }
}
```

---

## 6.4 업무 수정

```http
PATCH /api/projects/{projectId}/tasks/{taskId}
```

### 인증

필수

### 권한

* 업무 생성자
* 업무 담당자
* 프로젝트 `OWNER`

### Request

```json
{
  "title": "로그인 및 JWT 구현",
  "content": "로그인, 토큰 발급 및 인증 필터 구현",
  "assigneeId": 2
}
```

### Response

```json
{
  "success": true,
  "message": "업무가 수정되었습니다.",
  "data": {
    "taskId": 1,
    "title": "로그인 및 JWT 구현",
    "content": "로그인, 토큰 발급 및 인증 필터 구현",
    "assignee": {
      "userId": 2,
      "name": "김민호"
    },
    "updatedAt": "2026-08-12T11:00:00"
  }
}
```

---

## 6.5 업무 상태 변경

```http
PATCH /api/projects/{projectId}/tasks/{taskId}/status
```

### 인증

필수

### 권한

* 업무 담당자
* 업무 생성자
* 프로젝트 `OWNER`

### Request

```json
{
  "status": "IN_PROGRESS"
}
```

### 상태 값

```text
TODO
IN_PROGRESS
DONE
```

### Response

```json
{
  "success": true,
  "message": "업무 상태가 변경되었습니다.",
  "data": {
    "taskId": 1,
    "status": "IN_PROGRESS",
    "updatedAt": "2026-08-12T13:00:00"
  }
}
```

---

## 6.6 업무 담당자 변경

```http
PATCH /api/projects/{projectId}/tasks/{taskId}/assignee
```

### 인증

필수

### 권한

* 업무 생성자
* 프로젝트 `OWNER`

### Request

```json
{
  "assigneeId": 3
}
```

담당자를 해제하는 경우 다음과 같이 요청할 수 있다.

```json
{
  "assigneeId": null
}
```

### Response

```json
{
  "success": true,
  "message": "업무 담당자가 변경되었습니다.",
  "data": {
    "taskId": 1,
    "assignee": {
      "userId": 3,
      "name": "이주원"
    }
  }
}
```

---

## 6.7 업무 삭제

```http
DELETE /api/projects/{projectId}/tasks/{taskId}
```

### 인증

필수

### 권한

* 업무 생성자
* 프로젝트 `OWNER`

### Response

```json
{
  "success": true,
  "message": "업무가 삭제되었습니다.",
  "data": null
}
```

---

# 7. 서비스 상태 API

## 7.1 애플리케이션 Health Check

Spring Boot Actuator에서 제공한다.

```http
GET /actuator/health
```

### Response

```json
{
  "status": "UP"
}
```

---

## 7.2 Liveness Probe

```http
GET /actuator/health/liveness
```

### Response

```json
{
  "status": "UP"
}
```

---

## 7.3 Readiness Probe

```http
GET /actuator/health/readiness
```

### Response

```json
{
  "status": "UP"
}
```

---

## 7.4 Prometheus Metrics

```http
GET /actuator/prometheus
```

Prometheus가 Backend 애플리케이션 메트릭을 수집하는 데 사용한다.

---

## 7.5 서비스 상태 조회

Frontend에서 사용하기 위한 간단한 API이다.

```http
GET /api/system/status
```

### 인증

프로젝트 정책에 따라 선택

### Response

```json
{
  "success": true,
  "message": "서비스 상태를 조회했습니다.",
  "data": {
    "status": "UP",
    "version": "a82f13c",
    "checkedAt": "2026-08-12T14:00:00"
  }
}
```

버전 값은 환경변수 또는 빌드 정보로 제공한다.

---

# 8. API 요약

## 인증

```text
POST   /api/auth/signup
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/users/me
```

## 프로젝트

```text
POST   /api/projects
GET    /api/projects
GET    /api/projects/{projectId}
PATCH  /api/projects/{projectId}
DELETE /api/projects/{projectId}
```

## 프로젝트 팀원

```text
POST   /api/projects/{projectId}/members
GET    /api/projects/{projectId}/members
DELETE /api/projects/{projectId}/members/{userId}
```

## 업무

```text
POST   /api/projects/{projectId}/tasks
GET    /api/projects/{projectId}/tasks
GET    /api/projects/{projectId}/tasks/{taskId}
PATCH  /api/projects/{projectId}/tasks/{taskId}
PATCH  /api/projects/{projectId}/tasks/{taskId}/status
PATCH  /api/projects/{projectId}/tasks/{taskId}/assignee
DELETE /api/projects/{projectId}/tasks/{taskId}
```

## 운영 상태

```text
GET /api/system/status
GET /actuator/health
GET /actuator/health/liveness
GET /actuator/health/readiness
GET /actuator/prometheus
```

---

# 9. 2차 프로젝트 필수 API

개발 일정이 부족한 경우 다음 API를 우선 구현한다.

```text
POST  /api/auth/signup
POST  /api/auth/login
GET   /api/users/me

POST  /api/projects
GET   /api/projects
GET   /api/projects/{projectId}

POST  /api/projects/{projectId}/members
GET   /api/projects/{projectId}/members

POST  /api/projects/{projectId}/tasks
GET   /api/projects/{projectId}/tasks
GET   /api/projects/{projectId}/tasks/{taskId}
PATCH /api/projects/{projectId}/tasks/{taskId}
PATCH /api/projects/{projectId}/tasks/{taskId}/status
DELETE /api/projects/{projectId}/tasks/{taskId}

GET /api/system/status
GET /actuator/health
GET /actuator/health/liveness
GET /actuator/health/readiness
GET /actuator/prometheus
```

프로젝트 수정·삭제와 프로젝트 팀원 삭제는 선택 기능으로 처리할 수 있다.

---

# 10. 3차 프로젝트 확장 API

3차 프로젝트에서는 다음 API를 추가한다.

```text
/api/projects/{projectId}/pipelines
/api/projects/{projectId}/deployments
/api/projects/{projectId}/kubernetes/pods
/api/projects/{projectId}/kubernetes/deployments
/api/projects/{projectId}/logs
/api/projects/{projectId}/notifications
/api/tasks/{taskId}/comments
/api/tasks/{taskId}/attachments
```

추가 기능은 다음과 같다.

* GitLab Pipeline 조회
* 배포 이력 조회
* Kubernetes Pod 상태 조회
* Kubernetes Deployment 상태 조회
* 로그 조회
* 댓글
* 첨부파일
* 알림
* 수동 배포
* 롤백


### 대상 문서

Wiki - API Specification

### 세부 작업

_No response_