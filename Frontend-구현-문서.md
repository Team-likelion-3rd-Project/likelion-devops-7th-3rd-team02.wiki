DevFlow 2차 프로젝트 Frontend에서 실제로 구현한 기능, API 연동, 상태 처리, 배포 구성과 주요 설계 결정을 정리한 문서입니다.

구분 | 내용
-- | --
담당 영역 | Frontend
담당자 | 이주원
기준 시점 | DevFlow 2차 프로젝트 MVP 구현 완료
최종 수정일 | 2026-08-19

# Frontend 구현 문서

DevFlow 2차 프로젝트 Frontend에서 실제로 구현한 기능, API 연동, 상태 처리, 배포 구성과 주요 설계 결정을 정리한 문서입니다.

> 본 문서는 실제 구현된 코드를 기준으로 작성합니다.
> 구현하지 않은 기능은 `2차 제외` 또는 `3차 검토`로 표기합니다.
> 코드와 API 기준 명칭은 `Task`이며, 사용자 화면에서는 `작업`으로 표시합니다.

### 문서 범위

팀 전체 관점의 내용은 각 주제별 위키 문서에서 관리하며, 본 문서는 Frontend 담당 영역의 구현 방식과 설계 판단을 다룹니다.

| 내용 | 문서 |
|---|---|
| 사용 기술 목록 | [[기술 스택]] |
| Repository 전체 디렉터리 구조 | [[프로젝트 구조]] |
| API 요청 · 응답 명세 | [[API 명세서]] |
| 문제 발생 이력과 해결 과정 | [[트러블슈팅]] |

---

## 목차

1. [개요](#1-개요)
2. [주요 설계 결정](#2-주요-설계-결정)
3. [Frontend 구조](#3-frontend-구조)
4. [인증](#4-인증)
5. [권한 처리](#5-권한-처리)
6. [기능별 구현](#6-기능별-구현)
7. [ProjectDetailPage 리팩토링](#7-projectdetailpage-리팩토링)
8. [공통 상태 처리](#8-공통-상태-처리)
9. [스타일 관리](#9-스타일-관리)
10. [빌드 및 배포 구성](#10-빌드-및-배포-구성)
11. [통합 테스트 결과](#11-통합-테스트-결과)
12. [2차 제외 및 3차 검토 사항](#12-2차-제외-및-3차-검토-사항)
13. [관련 문서](#13-관련-문서)

---

## 1. 개요

DevFlow Frontend는 사용자가 회원가입과 로그인을 수행한 뒤 참여 중인 프로젝트와 Task를 관리하고, Backend Health 상태를 확인할 수 있도록 구성한 React 기반 SPA입니다.

Backend와는 JWT Bearer Token 인증을 사용하는 REST API로 통신하며, 빌드 결과물은 Nginx 이미지에 포함하여 Kubernetes 환경에 배포합니다.

### 핵심 사용자 흐름

```text
회원가입 및 로그인
→ 프로젝트 생성 및 조회
→ 프로젝트 멤버 조회 및 등록
→ Task 생성 및 관리
→ Backend Health 상태 확인
```

### 구현 범위

| 영역 | 구현 내용 |
|---|---|
| 인증 | 회원가입, 로그인, 현재 사용자 조회, 로그아웃, 인증 Route 보호 |
| 프로젝트 | 목록 조회, 생성, 상세 조회 |
| 멤버 | 목록 조회, OWNER 전용 멤버 등록, 역할 표시 |
| Task | 목록 조회, 생성, 상태 변경, 담당자 변경, 칸반 보드 |
| 모니터링 | Backend Health 조회 및 Service Status 표시 |
| 공통 | Header, Sidebar, MainLayout, Modal, Loading / Error / Empty 상태 |
| 배포 | Docker Multi-stage Build, Nginx 정적 파일 서빙 |
| 테스트 | 주요 기능 API 통합 테스트 및 배포 환경 검증 |

신규 기능 개발은 완료했으며, 프로젝트 종료 전까지는 안정화와 문서 정리를 중심으로 진행합니다.

---

## 2. 주요 설계 결정

구현 과정에서 실제 API 응답과 데이터 동작을 확인한 뒤 방향을 조정한 항목입니다. 상세 내용은 각 항목의 해당 절에서 다룹니다.

| 결정 | 배경 | 상세 |
|---|---|---|
| 프로젝트 날짜를 `createdAt`으로 표시 | 하위 리소스 변경이 `Project.updatedAt`에 반영되지 않음 | [6.2](#62-프로젝트-상세) |
| 역할을 멤버 목록 기준으로 판별 | 프로젝트 목록 응답에 `role`이 없음 | [5.1](#51-역할-판별-기준) |
| API 호출 경로 단일화 | 중복 호출과 화면 간 상태 불일치 방지 | [3.1](#31-api-요청-경로-규칙) |
| Health 조회 상태 분리 | Health 장애가 다른 화면 렌더링에 영향을 주지 않도록 | [7.3](#73-custom-hook) |
| Dockerfile Build Argument 기본값 지정 | CI에서 환경변수 미전달 시 API 경로 누락 | [10.3](#103-dockerfile) |
| 인증 정보를 `sessionStorage`에 저장 | `localStorage`가 동일 Origin의 창·탭에서 공유되어 계정 정보가 덮어써짐 | [4.2](#42-access-token-처리) |

---

## 3. Frontend 구조

Repository 전체 디렉터리 구조는 [[프로젝트 구조]] 문서에서 관리하며, 본 절에서는 `frontend/src` 내부의 책임 구분을 정리합니다.

| 폴더 | 책임 | 주요 구성 |
|---|---|---|
| `api` | Backend 요청 함수와 Axios 공통 설정 | `axios`, `authApi`, `projectApi`, `memberApi`, `taskApi`, `healthApi` |
| `components` | 화면 영역별 UI와 사용자 입력 | `TaskBoard`, `MemberPanel`, `ProjectInfoPanel`, `HealthSection`, `ServiceStatusPanel`, `Header`, `Loading`, `ErrorMessage` |
| `context` | 전역 상태 관리 | `ProjectContext`, `ProjectProvider` |
| `hooks` | 화면 단위 데이터 조회와 상태 갱신 흐름 | `useProjectDetailData` |
| `pages` | Route 단위 화면과 하위 컴포넌트 조합 | `LoginPage`, `SignupPage`, `ProjectListPage`, `ProjectDetailPage` |
| `routes` | Route 정의와 인증 Route 보호 | `AppRouter` |
| `utils` | 인증 저장소, 역할 판별, Task 정규화 | `authStorage`, `projectRole`, `task`, `date` |


### 3.1 API 요청 경로 규칙

표시 컴포넌트에서 Backend를 직접 호출하지 않고, 다음 경로를 통해서만 요청합니다.

```text
Page 또는 Custom Hook
→ API Module
→ Axios Client
→ Backend
```

이 규칙으로 동일 API 중복 호출, 컴포넌트별 인증 Header 처리 중복, 오류 처리 방식 불일치, 화면 간 데이터 상태 불일치를 방지합니다.

### 3.2 라우팅

| 경로 | 화면 | 인증 필요 |
|---|---|:---:|
| `/login` | 로그인 | X |
| `/signup` | 회원가입 | X |
| `/projects` | 프로젝트 목록 | O |
| `/projects/:projectId` | 프로젝트 상세 | O |

인증이 필요한 Route는 `AppRouter`에서 `sessionStorage`의 Access Token 유무를 확인하며, Token이 없으면 로그인 화면으로 이동합니다.

Health 상태는 독립 화면을 만들지 않고 프로젝트 상세 화면의 컴포넌트(`HealthSection`, `ServiceStatusPanel`)에서 표시합니다.

---

## 4. 인증

### 4.1 인증 흐름

```text
회원가입
→ 로그인
→ Access Token 저장
→ GET /api/users/me 로 현재 사용자 조회
→ 프로젝트 목록 화면 이동
```
로그인 응답에는 `user` 객체가 포함되지만, 현재 구현은 Token만 저장한 뒤 `GET /api/users/me`로 사용자 정보를 조회합니다. 로그인 시 응답의 `user`를 그대로 사용하면 요청을 한 번 줄일 수 있으며, 3차에서 정리할 예정입니다.

### 4.2 Access Token 처리

로그인 성공 시 응답의 `accessToken`과 `tokenType`을 `sessionStorage`에 저장합니다.

인증 정보 접근은 여러 파일에서 직접 처리하지 않고 `src/utils/authStorage.js`로 일원화합니다.

| 함수 | 역할 |
|---|---|
| `getAccessToken` / `setAccessToken` / `removeAccessToken` | Access Token 조회 · 저장 · 삭제 |
| `getTokenType` / `setTokenType` / `removeTokenType` | Token Type 조회 · 저장 · 삭제 (기본값 `Bearer`) |
| `clearAuthStorage` | 인증 정보 일괄 삭제 |

Axios 요청 인터셉터에서 현재 탭의 저장소를 읽어 Header를 구성하므로, 개별 API 함수는 Token을 직접 다루지 않습니다.

```js
const accessToken = getAccessToken()
const tokenType = getTokenType()

if (accessToken) {
  config.headers.Authorization = `${tokenType} ${accessToken}`
}
```

로그인과 회원가입 요청에는 인증 Header를 사용하지 않습니다.

#### 저장소 선택 기준

초기에는 `localStorage`를 사용했으나, 동일 Origin의 창과 탭이 저장소를 공유하기 때문에 여러 계정으로 동시에 로그인하면 마지막 로그인 계정의 Token이 기존 Token을 덮어썼습니다.

```text
창 A에서 OWNER 로그인   → localStorage에 OWNER Token 저장
창 B에서 MEMBER 로그인  → 동일 저장소에 MEMBER Token 저장
결과                    → 두 창 모두 MEMBER 계정으로 동작
```

Backend는 계정별 JWT를 정상 발급하고 있었으며, 원인은 Frontend의 저장소 선택이었습니다.

탭 단위로 분리되는 `sessionStorage`로 변경하여 다음 동작을 확보했습니다.

| 상황 | 동작 |
|---|---|
| 서로 다른 탭에서 다른 계정 로그인 | 각 탭의 인증 정보가 독립적으로 유지 |
| 같은 탭에서 새로고침 | 로그인 상태 유지 |
| 한 탭에서 로그아웃 | 다른 탭의 로그인 상태에 영향 없음 |
| 탭을 닫음 | 해당 탭의 인증 정보 제거 |

권한별 UI 동작을 OWNER와 MEMBER 계정으로 동시에 검증할 수 있어, 개발 중 권한 테스트에도 유리합니다.

> 탭을 닫으면 재로그인이 필요한 점은 `sessionStorage`의 특성입니다. 로그인 상태를 장기간 유지하려면 Refresh Token 도입이 필요하며, 3차에서 검토합니다.

### 4.3 인증 실패 처리

```text
인증 실패 응답 확인
→ clearAuthStorage() 로 인증 정보 제거
→ 로그인 화면 이동
→ 인증 만료 또는 로그인 필요 안내
```
Header의 로그아웃도 동일하게 `clearAuthStorage()`를 호출한 뒤 로그인 화면으로 이동합니다.
현재 Backend의 Spring Security 설정에 따라 JWT가 없거나 잘못된 요청이 `403 Forbidden`으로 반환되는 경우가 있어, Frontend에서는 인증 실패와 권한 부족을 함께 고려하여 처리합니다. 

> 인증 실패 응답을 `401 Unauthorized`로 통일하는 작업은 Backend 인증 구조 개선 시 함께 검토합니다.

### 4.4 사용자 정보 관리

Storage에서 관리하는 값은 `accessToken`과 `tokenType` 두 가지입니다.

현재 로그인한 사용자 정보(`currentUser`)는 Storage가 아니라 `ProjectProvider`의 React Context 상태로 관리하며, 로그인 이후 `GET /api/users/me` 응답으로 채웁니다.

| 값 | 관리 위치 | 이유 |
|---|---|---|
| `accessToken` · `tokenType` | `sessionStorage` | 새로고침 후에도 인증 유지 필요 |
| `currentUser` | React Context | 화면 렌더링에만 사용, Token으로 언제든 재조회 가능 |

### 4.5 회원가입 입력 검증

요청 전 Frontend에서 다음을 확인합니다.

- 이름 입력 여부
- 이메일 입력 여부 및 형식
- 비밀번호 8자 이상
- 비밀번호와 비밀번호 확인 값 일치

이메일 중복은 Frontend에서 사전 확인할 수 없으므로 Backend의 `DUPLICATE_EMAIL` 응답으로 처리하며, 비밀번호 확인 값 일치는 Frontend 전용 검증입니다.

---

## 5. 권한 처리

### 5.1 역할 판별 기준

`GET /api/projects` 응답에는 현재 사용자의 `role`이 포함되지 않습니다. 따라서 전역 사용자 정보나 `ownerId`만으로 역할을 판단하지 않고, **프로젝트 상세 화면에서 조회한 멤버 목록을 기준으로** 판별합니다.

```text
프로젝트 목록 화면   역할을 판단하지 않음
프로젝트 상세 화면   멤버 목록에서 현재 사용자의 role 확인
```

> 프로젝트 목록 응답에 `myRole`과 같은 필드가 추가되면 이 판별 로직을 단순화할 수 있습니다.

### 5.2 판별 유틸

```js
export const getCurrentProjectRole = (members, userId) => {
  if (!members || !userId) return null

  const currentMember = members.find((member) => member.userId === userId)

  return currentMember?.role ?? null
}
```

```js
const isOwner =
  getCurrentProjectRole(memberList, currentUser?.userId) === 'OWNER'
```

### 5.3 역할별 기능

| 기능 | OWNER | MEMBER |
|---|:---:|:---:|
| 프로젝트 조회 | O | O |
| 프로젝트 멤버 조회 | O | O |
| 프로젝트 멤버 등록 | O | X |
| Task 생성 | O | O |
| Task 상태 변경 | O | O |
| Task 담당자 변경 | O | O |

- OWNER에게만 멤버 등록 버튼과 Modal을 표시하며, MEMBER 계정에서는 렌더링하지 않습니다.
- UI 제한과 별개로 Backend에서도 권한을 검증하며, MEMBER가 멤버 등록 API를 직접 요청하면 `403 Forbidden`이 반환됩니다.

2차 MVP에서는 OWNER와 MEMBER 모두 Task 생성, 상태 변경, 담당자 변경이 가능합니다.

---

## 6. 기능별 구현

각 API의 요청 · 응답 형식은 [[API 명세서]] 문서를 따르며, 본 절에서는 Frontend가 실제로 사용하는 API와 화면 처리 방식을 정리합니다.

### 6.1 프로젝트 목록

| 기능 | Method | 경로 |
|---|---|---|
| 프로젝트 목록 조회 | GET | `/api/projects` |
| 프로젝트 생성 | POST | `/api/projects` |

프로젝트 카드에는 이름, 설명, OWNER 이름, 생성일을 표시합니다.

목록 API 응답에 존재하지 않는 `role`, `updatedAt`, 멤버 수, Task 수는 표시하지 않습니다.

생성 Modal에서 이름과 설명을 입력하여 프로젝트를 생성하며, 생성자는 Backend에서 OWNER로 자동 등록됩니다.

`2차 제외` 검색, 필터, 페이지네이션

### 6.2 프로젝트 상세

| 기능 | Method | 경로 |
|---|---|---|
| 프로젝트 상세 조회 | GET | `/api/projects/{projectId}` |

한 화면에서 프로젝트 기본 정보, 멤버, Task 칸반 보드, Backend Health, Service Status를 확인합니다.

기본 정보로 이름, 설명, OWNER 이름, 프로젝트 생성일을 표시합니다.

#### 날짜 표시 기준

초기에는 `project.updatedAt`으로 `최근 업데이트`를 표시했으나, 실제 데이터를 확인한 결과 다음 문제가 있었습니다.

- Task 상태를 변경해도 `Project.updatedAt`이 갱신되지 않음
- Task 담당자를 변경해도 갱신되지 않음
- 멤버가 추가되어도 갱신되지 않음
- 프로젝트 수정 기능이 2차 범위에 없어 값이 변할 여지가 없음

데이터의 실제 의미와 맞추기 위해 다음과 같이 변경했습니다.

```text
최근 업데이트         →  프로젝트 생성일
project.updatedAt    →  project.createdAt
```

정확한 필드명은 `createdAt`이며 `createAt`은 잘못된 표기입니다.

> 프로젝트 하위 리소스의 활동 시각은 추후 `lastActivityAt`과 같은 별도 필드로 관리하는 방향을 검토합니다.

### 6.3 프로젝트 멤버

| 기능 | Method | 경로 |
|---|---|---|
| 멤버 목록 조회 | GET | `/api/projects/{projectId}/members` |
| 멤버 등록 | POST | `/api/projects/{projectId}/members` |

멤버 영역에는 이름, 이메일, `OWNER` / `MEMBER` 역할을 표시합니다.

OWNER는 가입된 사용자의 이메일을 입력하여 멤버를 등록하며, 중복 등록 시 Backend의 `DUPLICATE_PROJECT_MEMBER` 응답을 처리합니다.

프로젝트 생성 시 생성자가 자동으로 OWNER 멤버로 등록되므로, 정상적인 프로젝트의 멤버 목록에는 항상 최소 1명이 포함됩니다.

`2차 제외` 멤버 삭제

### 6.4 Task 관리

| 기능 | Method | 경로 |
|---|---|---|
| Task 목록 조회 | GET | `/api/projects/{projectId}/tasks` |
| Task 생성 | POST | `/api/projects/{projectId}/tasks` |
| 상태 변경 | PATCH | `/api/projects/{projectId}/tasks/{taskId}/status` |
| 담당자 변경 | PATCH | `/api/projects/{projectId}/tasks/{taskId}/assignee` |

Backend에는 Task 상세 조회 API가 존재하지만, Frontend는 목록 API의 데이터와 현재 선택된 Task 상태를 사용하므로 별도로 호출하지 않습니다.

#### 칸반 보드 컬럼

상태별 컬럼 정보를 상수로 관리하여 동일한 마크업 반복을 제거했습니다.

```js
const TASK_COLUMNS = [
  { status: 'TODO',        title: 'To Do',       dotClass: 'todo' },
  { status: 'IN_PROGRESS', title: 'In Progress', dotClass: 'progress' },
  { status: 'DONE',        title: 'Done',        dotClass: 'done' },
]
```

#### 담당자 표시 정규화

`assigneeName`은 담당자가 없으면 `null`이므로 화면 표시용 값으로 정규화합니다.

```js
export const normalizeTask = (task) => ({
  ...task,
  assignee: task.assigneeName ?? '담당자 없음',
})
```

#### 처리 규칙

- 신규 Task의 초기 상태는 Backend에서 `TODO`로 설정합니다.
- 담당자는 프로젝트 멤버 중에서 선택하며, 프로젝트 외 사용자를 지정하면 `INVALID_TASK_ASSIGNEE` 오류를 처리합니다.
- 변경 성공 시 로컬 상태를 갱신하여 화면에 즉시 반영하고, 실패 시 기존 상태를 유지한 채 오류를 표시합니다.

`2차 제외` Task 제목·설명 일반 수정, Task 삭제 (Backend API 미구현)

### 6.5 Backend Health

| 기능 | Method | 경로 |
|---|---|---|
| Health 조회 | GET | `/actuator/health` |

| 컴포넌트 | 역할 |
|---|---|
| `HealthSection` | Health 응답과 Loading / Error 상태 표시 |
| `ServiceStatusPanel` | Health 결과 기반 서비스 연결 상태 요약 |

정상 판단 기준은 HTTP `200 OK`이고 응답의 `status`가 `UP`인 경우이며, 요청에 실패하면 연결 실패 또는 상태 확인 불가로 표시합니다.

업무 API는 `/api` Prefix를 사용하지만 Actuator는 Root 경로를 사용하므로, `healthApi`는 공통 Client의 Base URL을 사용하지 않고 별도 경로로 요청합니다.

---

## 7. ProjectDetailPage 리팩토링

### 7.1 배경

초기 `ProjectDetailPage`는 다음을 모두 한 파일에서 처리했습니다.

```text
프로젝트 · 멤버 · Task · Health 조회
+ 각 영역 UI 렌더링
+ Modal 상태 관리
+ Task 및 멤버 상태 갱신
```

페이지의 책임이 과도해지고 데이터 처리와 UI 코드가 혼합되어 유지보수가 어려워졌습니다.

### 7.2 구조

```text
ProjectDetailPage
├── useProjectDetailData
├── ProjectInfoPanel
├── MemberPanel
├── TaskBoard
├── HealthSection
└── ServiceStatusPanel
```

리팩토링 이후 `ProjectDetailPage`는 하위 컴포넌트 조합과 이벤트 연결을 담당하는 컨테이너 역할만 수행합니다.

### 7.3 Custom Hook

`useProjectDetailData`에서 프로젝트 상세, 멤버 목록, Task 목록, Backend Health 조회를 함께 관리합니다.

| 반환값 | 용도 |
|---|---|
| `projectDetail` | 프로젝트 기본 정보 |
| `memberList` / `setMemberList` | 멤버 목록 및 등록 후 갱신 |
| `taskList` / `setTaskList` | Task 목록 및 상태·담당자 변경 후 갱신 |
| `healthStatus` / `healthHttpStatus` | Health 응답 상태 |
| 데이터별 `loading` / `error` | 영역별 상태 표시 |

Health 조회를 별도 상태로 분리하여, Health API 오류가 발생해도 프로젝트·멤버·Task 영역은 정상적으로 렌더링됩니다.

### 7.4 결과

- 페이지와 표시 컴포넌트의 책임을 분리했습니다.
- 동일 API의 중복 호출을 제거했습니다.
- 데이터별 Loading / Error / Empty 처리를 일관되게 적용했습니다.
- OWNER · MEMBER 권한 처리 동작을 그대로 유지했습니다.

---

## 8. 공통 상태 처리

### 8.1 Loading

- API 요청 중 Loading 상태를 표시합니다.
- 생성·등록·변경 요청 중에는 버튼을 비활성화하여 중복 요청을 방지합니다.
- 요청 완료 후 Loading 상태를 해제합니다.

### 8.2 Error

| 오류 유형 | 처리 방식 |
|---|---|
| 입력값 오류 | 입력 항목 주변에 안내 메시지 표시 |
| 인증 오류 | 인증 정보 제거 후 로그인 화면 이동 |
| 권한 오류 | 기능을 사용할 수 없다는 안내 표시 |
| 조회 오류 | 오류 메시지와 다시 시도 기능 제공 |
| 생성·등록 오류 | 입력값과 Modal을 유지한 상태로 오류 표시 |
| 상태·담당자 변경 오류 | 기존 상태 유지 후 실패 메시지 표시 |

Backend 오류 응답의 `code`를 기준으로 사용자 메시지를 매핑합니다.

| Error Code | 사용자 메시지 |
|---|---|
| `INVALID_CREDENTIALS` | 이메일 또는 비밀번호가 올바르지 않습니다. |
| `NOT_FOUND` | 요청한 정보를 찾을 수 없습니다. |
| `PROJECT_MEMBER_NOT_FOUND` | 프로젝트 멤버를 찾을 수 없습니다. |
| `INVALID_REQUEST` | 입력한 정보를 다시 확인해주세요. |
| `UNAUTHORIZED` | 로그인이 필요하거나 인증이 만료되었습니다. |
| `FORBIDDEN` | 해당 기능을 사용할 권한이 없습니다. |
| `INVALID_TASK_ASSIGNEE` | 프로젝트에 참여하지 않은 사용자는 담당자로 지정할 수 없습니다. |
| `TASK_NOT_FOUND` | 업무를 찾을 수 없습니다. |
| `DUPLICATE_EMAIL` | 이미 사용 중인 이메일입니다. |
| `DUPLICATE_PROJECT_MEMBER` | 이미 프로젝트에 등록된 팀원입니다. |
| `INTERNAL_SERVER_ERROR` | 서버 오류가 발생했습니다. 잠시 후 다시 시도해주세요. |

Backend의 상세 예외 메시지나 내부 정보는 사용자 화면에 노출하지 않습니다.

### 8.3 Empty

| 화면 | 안내 문구 | 제공 기능 |
|---|---|---|
| 프로젝트 목록 | 참여 중인 프로젝트가 없습니다. | 프로젝트 생성 |
| Task 목록 | 등록된 Task가 없습니다. | Task 생성 |
| Health | 상태 정보를 확인할 수 없습니다. | 상태 다시 확인 |

멤버 목록은 생성자가 자동으로 OWNER로 등록되므로 정상 상태에서 빈 목록이 발생하지 않습니다.

---

## 9. 스타일 관리

흰 배경을 기준으로 파스텔 계열 색상을 제한적으로 사용하며, 붉은색은 오류와 장애 상태에만 사용합니다.

### 정리 기준

- 사용하지 않는 선택자와 중복 선택자 제거
- 주석은 큰 영역 구분에만 사용
- 카드와 Modal 디자인 통일
- `hover` / `focus` 상태 보완
- 긴 텍스트 말줄임 및 줄바꿈 처리
- 주요 해상도 레이아웃 대응

### 레이아웃 오버플로 방지

긴 텍스트가 입력되어도 요소가 컨테이너를 벗어나지 않도록, flex · grid 컨테이너에 최소 크기 제약을 적용합니다.

```css
grid → grid-template-columns: minmax(0, 1fr)
flex → min-width: 0
```

flex · grid 자식의 기본 최소 크기는 콘텐츠 크기이므로, `text-overflow: ellipsis`만으로는 잘리지 않습니다. 텍스트 요소까지 내려오는 모든 조상에 제약이 필요합니다.

### 주요 CSS 파일

| 구분 | 파일 |
|---|---|
| 페이지 | `ProjectListPage.css`, `ProjectDetailPage.css`, Auth 관련 CSS |
| 레이아웃 | `MainLayout.css`, `Header.css`, `Sidebar.css` |
| 컴포넌트 | `ProjectCard.css`, `TaskCard.css` |
| Modal | `ProjectCreateModal.css`, `MemberCreateModal.css`, `TaskCreateModal.css`, `TaskEditModal.css`, `ProfileModal.css`, `ConfirmModal.css` |
| 공통 | 상태 메시지 CSS |

---

## 10. 빌드 및 배포 구성

Pipeline 단계와 배포 흐름 전반은 [[CI CD 파이프라인]] 문서에서 관리하며, 본 절에서는 Frontend 이미지 구성과 환경변수 처리 방식을 정리합니다.

### 10.1 환경변수

Vite 환경변수는 런타임이 아니라 **빌드 시점에 정적으로 치환**되므로, 배포 환경의 API 경로는 Frontend 이미지 빌드 시 결정됩니다.

```env
VITE_API_BASE_URL=/api
```

공통 API 설정에서 한 번만 읽어 사용하며, 개별 컴포넌트에 Backend Host를 직접 작성하지 않습니다.

```js
const apiBaseUrl = import.meta.env.VITE_API_BASE_URL
```

| 환경 | 업무 API | Health API |
|---|---|---|
| 로컬 | `http://localhost:8080/api` | `http://localhost:8080/actuator/health` |
| Kubernetes | `/api` | `/actuator/health` |

### 10.2 Vite Proxy

Backend Controller가 `/api` Prefix를 포함하므로 Proxy에서 `/api`를 제거하는 `rewrite`는 사용하지 않습니다.

```js
export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    proxy: {
      '/api':      { target: 'http://localhost:8080', changeOrigin: true },
      '/actuator': { target: 'http://localhost:8080', changeOrigin: true },
    },
  },
})
```

### 10.3 Dockerfile

```dockerfile
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

ARG VITE_API_BASE_URL=/api
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}

RUN npm run build


FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

```text
Node 환경에서 React Build
→ dist 디렉터리 생성
→ Nginx Image에 Build 결과 복사
→ Nginx에서 정적 파일 제공
```

`VITE_API_BASE_URL`의 기본값을 `/api`로 지정하여, GitLab CI에서 Build Argument를 전달하지 않아도 정상적인 API 경로가 적용되도록 구성했습니다.

> 배포 환경에서 발생한 API 경로 누락 문제의 원인 분석과 해결 과정은 [[트러블슈팅]] 문서에서 확인할 수 있습니다.

---

## 11. 통합 테스트 결과

Frontend 화면과 Browser Developer Tools의 Network 탭을 기준으로 주요 기능을 검증했습니다.

| 구분 | 검증 항목 |
|---|---|
| 인증 | 회원가입, 로그인, 현재 사용자 조회, 인증 없는 접근 |
| 프로젝트 | 생성, 목록 조회, 상세 조회 |
| 멤버 | 등록, 목록 조회, 중복 등록, MEMBER 권한 제한 |
| Task | 생성, 목록 조회, 상태 변경, 담당자 변경 |
| 권한 | 프로젝트 비참여 사용자 접근 차단 |
| 모니터링 | Backend Health 조회 |
| 배포 | API Base URL 및 배포 환경 요청 경로 확인 |
| 브라우저 | Console Error, React Warning, 의도하지 않은 Network 오류 |
| 안정성 | 중복 요청 방지, 오류 발생 시 기존 상태 유지 |
| Build | Production Build 및 Docker Image 생성 |
| 다중 계정 | 두 창에서 OWNER · MEMBER 동시 로그인 시 인증 정보 독립 유지 |
| 세션 | 새로고침 후 로그인 유지, 한 창 로그아웃 시 다른 창 영향 없음 |

```text
전체 테스트 결과          PASS
Console Error             0
React Warning             0
의도하지 않은 4xx / 5xx   0
```
안정성 테스트 과정에서 다음 문제를 발견하여 수정했습니다.

- 무효한 Access Token 상태에서 조회 실패 화면에 머무르던 문제
- 긴 문자열 입력 시 요소가 컨테이너를 벗어나던 문제
- 프로젝트 생성일이 ISO 원본 문자열로 노출되던 문제
- 담당자 목록이 존재하지 않는 필드를 key로 사용하던 문제

화면 진입 시 프로젝트별 멤버·Task를 개별 조회하는 문제는 Backend 응답 개선이 필요하여 3차로 이월했습니다.
---

## 12. 2차 제외 및 3차 검토 사항

### 12.1 2차 제외 항목

| 항목 | 사유 |
|---|---|
| 프로젝트 수정 · 삭제 | Backend API 2차 범위 제외 |
| 프로젝트 보관 · 복원 | 데이터 모델 및 API 미구현 |
| 프로젝트 멤버 삭제 | Backend API 2차 범위 제외 |
| Task 제목 · 설명 일반 수정 | Backend API 2차 범위 제외 |
| Task 삭제 | Backend API 2차 범위 제외 |
| Task 마감일 · 우선순위 | 데이터 모델 미포함 |
| 검색 및 필터 | 2차 범위 제외 |
| 페이지네이션 | Backend 미지원 |
| 칸반 Drag & Drop | 2차 범위 제외 |
| 댓글 및 언급 | 2차 범위 제외 |
| 알림 | 2차 범위 제외 |
| Grafana 데이터 직접 표시 | Frontend 2차 범위 제외 |

### 12.2 3차 검토 항목

3차 프로젝트에서는 다음 방향을 검토합니다. 세부 기능과 구현 범위는 팀 기획 확정 후 별도 문서에서 관리합니다.

| 구분 | 검토 내용 |
|---|---|
| 화면 구조 | 프로젝트 내부 메뉴 분리 (대시보드 · Task · 모니터링 · 멤버·설정) |
| 성능 | 프로젝트 목록 응답 개선(`memberCount`·`taskCount`·`myRole`)을 통한 프로젝트별 개별 조회 제거 |
| Task | 수정 · 삭제, 검색 · 필터, 상세 Drawer, 칸반 Drag & Drop |
| 협업 | 댓글, 알림 |
| 권한 | 프로젝트 권한 처리 고도화 |
| 모니터링 | CloudWatch 및 Kubernetes 운영 지표 시각화 |
| 연계 | 모니터링 경고와 장애 대응 Task 연결 |
| 스타일 | CSS 변수 기반 테마 구조 |
| 인증 | Refresh Token 도입 및 로그인 유지 정책 |

---

## 13. 관련 문서

### GitHub Wiki

* [[Home]]
* [[기능 요구사항]]
* [[비기능 요구사항]]
* [[API 명세서]]
* [[ERD]]
* [[기술 스택]]
* [[프로젝트 구조]]
* [[시스템 아키텍처]]
* [[AWS 인프라 아키텍처]]
* [[Kubernetes 구성]]
* [[CI CD 파이프라인]]
* [[모니터링 구성]]
* [[인프라 배포 가이드]]
* [[Git 브랜치 전략]]
* [[트러블슈팅]]

### Repository

| 문서 | 경로 |
|---|---|
| Frontend 화면 설계서 | `docs/frontend/Frontend_Design_Final.md` |
| Frontend API 통합 테스트 | `docs/frontend/Frontend_API_Test_Final.md` |
| Frontend 최종 구현 화면 | `docs/frontend/images/` |
| Frontend 소스 코드 | `frontend/` |