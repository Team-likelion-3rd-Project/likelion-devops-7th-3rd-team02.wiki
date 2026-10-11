### 작업 내용

# DevFlow 2차 프로젝트 Git 전략

## 1. 기본 운영 방식

* 형상 관리는 GitLab을 사용한다.
* 기본 브랜치는 `main`, 개발 통합 브랜치는 `develop`으로 구성한다.
* 모든 작업은 GitLab Issue를 생성한 뒤 작업 브랜치를 만들어 진행한다.
* `main`, `develop` 브랜치에는 직접 Push하지 않는다.
* 모든 병합은 Merge Request를 통해 진행한다.
* Merge Request는 최소 1명의 팀원 리뷰 후 병합한다.
* CI 파이프라인이 실패한 경우 병합하지 않는다.

---

## 2. 브랜치 구성

* `main`

  * 최종 배포 및 발표 기준 브랜치
  * 운영 Kubernetes 환경에 배포되는 코드
  * 직접 Push 금지

* `develop`

  * 개발 기능 통합 브랜치
  * 개발 Kubernetes 환경 배포 기준
  * 기능 개발 완료 후 Merge Request를 통해 병합

* `feature/*`

  * Frontend 및 Backend 기능 개발
  * 예시:

    * `feature/signup`
    * `feature/login`
    * `feature/project-api`
    * `feature/task-page`
    * `feature/health-check`

* `infra/*`

  * AWS 및 Kubernetes 인프라 작업
  * 예시:

    * `infra/aws-network`
    * `infra/kubernetes-base`
    * `infra/ingress`
    * `infra/rds`
    * `infra/rbac`
    * `infra/hpa`

* `ci/*`

  * GitLab CI/CD 파이프라인 작업
  * 예시:

    * `ci/backend-build`
    * `ci/docker-build`
    * `ci/kubernetes-deploy`
    * `ci/health-check`

* `monitoring/*`

  * Prometheus 및 Grafana 구성
  * 예시:

    * `monitoring/prometheus`
    * `monitoring/grafana-dashboard`
    * `monitoring/application-metrics`

* `fix/*`

  * 버그 수정
  * 예시:

    * `fix/login-error`
    * `fix/db-connection`
    * `fix/ingress-path`

* `docs/*`

  * 문서 작성 및 수정
  * 예시:

    * `docs/api-spec`
    * `docs/architecture`
    * `docs/troubleshooting`

---

## 3. 브랜치 흐름

```text
Issue 생성
→ 작업 브랜치 생성
→ 기능 구현
→ 로컬 테스트
→ Git Push
→ Merge Request 생성
→ CI 파이프라인 실행
→ 팀원 코드 리뷰
→ develop 병합
→ 개발 환경 배포 및 검증
→ main Merge Request 생성
→ 최종 검토
→ main 병합
→ 운영 환경 자동 배포
```

---

## 4. 브랜치 생성 기준

브랜치는 항상 최신 `develop`에서 생성한다.

```bash
git checkout develop
git pull origin develop
git checkout -b feature/project-api
```

작업 중 `develop` 변경 사항이 필요한 경우 최신 내용을 반영한다.

```bash
git checkout develop
git pull origin develop
git checkout feature/project-api
git merge develop
```

프로젝트에서는 이해하기 쉬운 방식으로 통일하기 위해 기본적으로 `merge` 방식을 사용한다.

---

## 5. Issue 운영 규칙

* 하나의 작업은 하나의 Issue로 관리한다.
* 하나의 Issue당 하나의 브랜치를 생성한다.
* Issue 제목에는 작업 영역을 표시한다.

예시:

```text
[Backend] 프로젝트 생성 API 구현
[Frontend] 로그인 화면 구현
[Infra] Backend Deployment 구성
[CI/CD] Docker 이미지 빌드 자동화
[Monitoring] Grafana 대시보드 구성
```

Issue에는 다음 내용을 작성한다.

* 작업 목적
* 작업 내용
* 담당자
* 완료 조건
* 관련 문서 또는 참고 자료
* 예상 결과

---

## 6. 커밋 메시지 규칙

커밋 메시지는 다음 형식을 사용한다.

```text
타입: 작업 내용
```

### 커밋 타입

* `feat`: 새로운 기능
* `fix`: 버그 수정
* `docs`: 문서 작성 및 수정
* `test`: 테스트 코드
* `refactor`: 코드 구조 개선
* `style`: 코드 형식 수정
* `chore`: 설정 및 기타 작업
* `infra`: AWS 및 Kubernetes 작업
* `ci`: CI/CD 설정
* `monitor`: 모니터링 설정

### 예시

```text
feat: 프로젝트 생성 API 구현
feat: 업무 상태 변경 화면 추가
fix: JWT 인증 오류 수정
infra: backend deployment 추가
infra: ingress 경로 설정
ci: Docker 이미지 빌드 단계 추가
monitor: Grafana backend 대시보드 구성
docs: 시스템 아키텍처 문서 작성
```

하나의 커밋에는 하나의 작업 목적만 포함한다.

---

## 7. Merge Request 규칙

Merge Request 제목은 다음 형식으로 작성한다.

```text
[영역] 작업 내용
```

예시:

```text
[Backend] 프로젝트 생성 API 구현
[Frontend] 프로젝트 목록 화면 구현
[Infra] Kubernetes 기본 리소스 구성
[CI/CD] GitLab 자동 배포 파이프라인 추가
```

Merge Request에는 다음 내용을 포함한다.

* 작업 목적
* 주요 변경 사항
* 테스트 결과
* 관련 Issue 번호
* 확인이 필요한 사항
* 화면 변경 시 캡처 이미지

예시:

```text
Closes #12
```

Merge Request가 병합되면 연결된 Issue가 자동 종료되도록 설정한다.

---

## 8. 코드 리뷰 기준

리뷰어는 다음 항목을 확인한다.

* 요구사항에 맞게 구현되었는가
* 기존 기능에 영향을 주지 않는가
* 불필요한 코드가 포함되지 않았는가
* 환경변수와 Secret이 노출되지 않았는가
* 로컬 환경에서 정상 실행되는가
* Docker 환경에서 정상 실행되는가
* Kubernetes 구성에 문제가 없는가
* CI 테스트가 통과했는가
* 문서 수정이 필요한 경우 반영되었는가

단순 승인만 하지 않고, 최소한 변경 파일과 실행 결과를 확인한다.

---

## 9. 브랜치 보호 규칙

### `main`

* 직접 Push 금지
* Merge Request 필수
* 승인 최소 1명
* CI 성공 필수
* Maintainer만 병합 가능
* 강제 Push 금지

### `develop`

* 직접 Push 금지
* Merge Request 필수
* 승인 최소 1명
* CI 성공 필수
* 강제 Push 금지

---

## 10. 브랜치별 CI/CD 동작

### `feature/*`, `infra/*`, `ci/*`, `monitoring/*`

* 코드 검사
* 단위 테스트
* Frontend 빌드 테스트
* Backend 빌드 테스트
* Kubernetes YAML 문법 검사
* Docker 이미지 빌드는 필요 시 수행
* Kubernetes 자동 배포는 수행하지 않음

### `develop`

* 코드 검사
* 전체 테스트
* Frontend·Backend 빌드
* Docker 이미지 생성
* GitLab Container Registry Push
* 개발 Kubernetes 환경 자동 배포
* Rollout 상태 확인
* Health Check 실행

### `main`

* 전체 테스트
* 운영용 Docker 이미지 생성
* Commit SHA 태그로 Registry Push
* 운영 Kubernetes 환경 Rolling Update
* Rollout 상태 확인
* Health Check 및 Smoke Test
* 배포 결과 확인

---

## 11. Docker 이미지 태그 전략

`latest` 태그만 사용하지 않고 Commit SHA를 기준으로 버전을 관리한다.

```text
frontend:<commit-sha>
backend:<commit-sha>
```

예시:

```text
frontend:a82f13c
backend:a82f13c
```

이를 통해 다음 정보를 연결한다.

```text
Git Commit
→ Docker 이미지
→ Kubernetes 배포 버전
→ 장애 발생 시 롤백 대상
```

필요한 경우 환경 구분 태그를 추가할 수 있다.

```text
backend:dev-a82f13c
backend:prod-a82f13c
```

---

## 12. 긴급 수정 방식

운영 배포 이후 긴급 오류가 발생한 경우 `main`에서 `fix/*` 브랜치를 생성한다.

```text
main
→ fix/critical-login-error
→ 수정 및 테스트
→ main Merge Request
→ 운영 재배포
→ develop에도 동일 수정 반영
```

긴급 수정이라도 `main`에 직접 Push하지 않는다.

---

## 13. 작업 완료 기준

다음 조건을 모두 만족해야 작업 완료로 판단한다.

* GitLab Issue가 생성되어 있다.
* 담당자가 지정되어 있다.
* 작업 브랜치에서 구현되었다.
* 로컬 테스트가 완료되었다.
* 필요한 경우 Docker 환경 테스트가 완료되었다.
* Merge Request가 생성되었다.
* CI 파이프라인이 성공했다.
* 팀원 리뷰를 받았다.
* `develop`에 병합되었다.
* 개발 환경에서 기능이 검증되었다.
* 관련 문서가 갱신되었다.

---

## 14. 최종 브랜치 구조

```text
main
└── develop
    ├── feature/auth
    ├── feature/project-api
    ├── feature/task-api
    ├── feature/frontend-dashboard
    ├── infra/aws-network
    ├── infra/kubernetes
    ├── infra/rds
    ├── ci/gitlab-pipeline
    ├── monitoring/prometheus
    ├── monitoring/grafana
    ├── docs/architecture
    └── fix/*
```

2차 프로젝트에서는 복잡한 Git Flow 대신 `main`, `develop`, 작업 브랜치로 구성된 단순 전략을 사용한다. 프로젝트 기간이 짧기 때문에 브랜치를 지나치게 세분화하지 않고, Issue와 Merge Request를 중심으로 협업 이력과 작업 상태를 관리한다.


### 대상 문서

기타

### 세부 작업

- [ ]
- [ ]
