# CI/CD Pipeline 설계 문서

**프로젝트:** DevFlow  
**CI/CD:** GitLab CI/CD  
**배포 환경:** AWS EKS  
**버전:** v2.0

---

## 1. 목적

DevFlow 프로젝트는 GitLab CI/CD를 이용하여 애플리케이션의 빌드, 테스트, Docker 이미지 생성, Container Registry Push, AWS/EKS 연결 검증, Kubernetes 배포 및 배포 후 상태 확인 과정을 자동화한다.

CI/CD 파이프라인을 통해 다음 목표를 달성한다.

- 반복적인 Build / Test / Deploy 작업 자동화
- Frontend / Backend 빌드 환경 표준화
- 테스트 실패 코드의 배포 차단
- Docker 이미지 생성 및 Registry Push 자동화
- Commit SHA 기반 이미지 버전 관리
- AWS / EKS 접근 상태 사전 검증
- Kubernetes Rolling Update 기반 무중단 배포
- 배포 후 Rollout 및 Health Check 자동 검증
- 장애 발생 시 Manual Rollback 지원
- 민감 정보와 환경별 설정을 코드에서 분리
- 배포 실패 원인의 빠른 확인 및 복구

---

## 2. 전체 CI/CD 구성

```text
Developer
    │
    │ Git Push
    ▼
GitLab Repository
    │
    ▼
GitLab Runner
(Docker Executor)
    │
    ├───────────────────────────────┐
    │                               │
    ▼                               ▼
Frontend Build                Backend Build
npm ci                        Gradle bootJar
npm run build
    │                               │
    └───────────────┬───────────────┘
                    │
                    ▼
              Backend Test
              Gradle Test
                    │
                    ▼
            Docker Image Build
              Frontend / Backend
                    │
                    ▼
        GitLab Container Registry
             Commit SHA Tag
                    │
                    ▼
            AWS / EKS Verify
        ┌───────────┴───────────┐
        │                       │
 AWS Authentication       kubectl / EKS
      Check               Connectivity Check
        │                       │
        └───────────┬───────────┘
                    │
                    ▼
              deploy-dev
               (Manual)
                    │
                    ▼
          Kubernetes Manifest
                Apply
                    │
                    ▼
       Commit SHA Image Deploy
                    │
                    ▼
             Rolling Update
                    │
                    ▼
           Rollout Status
                    │
                    ▼
          health-check-dev
                    │
                    ▼
       Deployment / Pod / Service
            Health Check

장애 발생 시
                    │
                    ▼
             rollback-dev
               (Manual)
                    │
                    ▼
           Previous Revision
                Restore
```

---

## 3. Pipeline Stage

현재 `.gitlab-ci.yml`의 Stage는 다음과 같이 구성한다.

```yaml
stages:
  - build
  - test
  - image
  - verify
  - deploy
```

각 Stage가 성공해야 다음 Stage로 진행된다.

---

## 4. Stage 1 - Build

### 목적

Frontend와 Backend 소스 코드가 정상적으로 빌드되는지 확인한다.

### Frontend Build

Job:

```text
frontend-build
```

환경:

```text
node:22-alpine
```

실행:

```bash
cd frontend
npm ci
npm run build
```

빌드 결과물:

```text
frontend/dist/
```

빌드 결과물은 GitLab Artifact로 저장한다.

### Backend Build

Job:

```text
backend-build
```

환경:

```text
gradle:8.14-jdk21
```

실행:

```bash
cd backend
chmod +x gradlew
./gradlew clean bootJar -x test --no-daemon
```

빌드 결과물:

```text
backend/build/libs/*.jar
```

Backend Test는 별도의 Test Job에서 수행하므로 Build Job에서는 테스트를 제외한다.

### 실패 시

Build 실패 시 이후 Image / Deploy Stage로 진행하지 않는다.

---

## 5. Stage 2 - Test

### 목적

Backend 변경사항이 기존 기능을 손상시키지 않는지 검증한다.

Job:

```text
backend-test
```

실행:

```bash
./gradlew test --no-daemon
```

테스트 실패 시 Docker 이미지 생성 및 배포 단계로 진행하지 않는다.

### 향후 개선

추가할 수 있는 테스트 항목은 다음과 같다.

- Integration Test
- API Test
- E2E Test
- Frontend Unit Test

---

## 6. Stage 3 - Docker Image Build

### 목적

Frontend와 Backend 애플리케이션을 Kubernetes에서 실행할 수 있는 Docker Image로 생성한다.

Job:

```text
frontend-image
backend-image
```

### Frontend

```bash
docker build \
  -t "$CI_REGISTRY_IMAGE/frontend:$CI_COMMIT_SHORT_SHA" \
  ./frontend
```

### Backend

```bash
docker build \
  -t "$CI_REGISTRY_IMAGE/backend:$CI_COMMIT_SHORT_SHA" \
  ./backend
```

생성된 이미지는 GitLab Container Registry에 Push한다.

```bash
docker push "$CI_REGISTRY_IMAGE/frontend:$CI_COMMIT_SHORT_SHA"
docker push "$CI_REGISTRY_IMAGE/backend:$CI_COMMIT_SHORT_SHA"
```

---

## 7. Docker Image Tag 정책

`latest` Tag는 사용하지 않는다.

모든 배포 이미지는 Git Commit의 Short SHA를 사용한다.

예:

```text
frontend:09ba071a
backend:09ba071a
```

전체 Registry 경로 예:

```text
team02-gitlab.manoit.co.kr:5050/root/devflow/frontend:09ba071a
team02-gitlab.manoit.co.kr:5050/root/devflow/backend:09ba071a
```

Commit SHA를 사용함으로써 다음이 가능하다.

- 어떤 코드가 배포됐는지 추적
- Frontend / Backend 배포 버전 확인
- 이전 Revision 확인
- Rollback 대상 식별
- `latest` 덮어쓰기로 인한 배포 불확실성 방지

---

## 8. Stage 4 - AWS / EKS Verify

실제 Kubernetes 배포 전에 GitLab Runner가 AWS와 EKS에 정상적으로 접근할 수 있는지 검증한다.

### AWS 인증 확인

Job:

```text
aws-eks-check
```

주요 명령:

```bash
aws --version
aws sts get-caller-identity

aws eks describe-cluster \
  --region ap-northeast-1 \
  --name devflow-dev-eks
```

### Kubernetes 접근 확인

Job:

```text
eks-kubectl-check
```

Runner에서 `kubectl`을 설치한 뒤 EKS kubeconfig를 생성한다.

```bash
aws eks update-kubeconfig \
  --region ap-northeast-1 \
  --name devflow-dev-eks
```

연결 확인:

```bash
kubectl get namespaces
```

이를 통해 실제 Deploy 전에 IAM / EKS / Kubernetes 접근 문제를 사전에 발견한다.

---

## 9. Stage 5 - Kubernetes Deploy

Job:

```text
deploy-dev
```

배포는 실제 Kubernetes 환경을 변경하므로 Manual Job으로 구성한다.

```yaml
when: manual
```

배포 스크립트:

```text
scripts/deploy.sh
```

### 배포 대상

```text
AWS EKS
Cluster: devflow-dev-eks
Namespace: devflow
```

### Kubernetes Resource 명명 규칙

```text
Frontend
Deployment : frontend
Container  : frontend
Service    : frontend-service

Backend
Deployment : backend
Container  : backend
Service    : backend-service
```

---

## 10. Kubernetes Manifest 적용

배포 과정에서 필요한 Manifest를 명시적으로 적용한다.

```text
k8s/
├── namespace.yaml
├── frontend/
├── backend/
├── ingress/
├── registry/
├── rbac/
└── monitoring/
```

배포 스크립트에서는 `.example.yaml` 등의 예제 파일이 실수로 적용되지 않도록 필요한 Manifest를 개별 지정한다.

예:

```bash
kubectl apply -f k8s/frontend/serviceaccount.yaml
kubectl apply -f k8s/frontend/configmap.yaml
kubectl apply -f k8s/frontend/service.yaml

kubectl apply -f k8s/backend/serviceaccount.yaml
kubectl apply -f k8s/backend/service.yaml
kubectl apply -f k8s/backend/hpa.yaml
```

---

## 11. Commit SHA 기반 Deployment

Kubernetes Deployment Manifest에는 다음과 같은 이미지 Placeholder를 유지한다.

```text
<IMAGE_TAG>
```

예:

```yaml
image: team02-gitlab.manoit.co.kr:5050/root/devflow/frontend:<IMAGE_TAG>
```

배포 시 `deploy.sh`에서 현재 GitLab Pipeline의 Commit SHA로 치환한다.

```bash
sed "s|<IMAGE_TAG>|$CI_COMMIT_SHORT_SHA|g" \
  k8s/frontend/deployment.yaml | kubectl apply -f -
```

Backend도 동일한 방식을 사용한다.

```bash
sed "s|<IMAGE_TAG>|$CI_COMMIT_SHORT_SHA|g" \
  k8s/backend/deployment.yaml | kubectl apply -f -
```

### 변경 이유

초기에는 다음 방식으로 구현하였다.

```text
Manifest Apply
      ↓
<IMAGE_TAG> Revision 생성
      ↓
kubectl set image
      ↓
Commit SHA Revision 생성
```

이 구조에서는 Rollback 시 `<IMAGE_TAG>`가 포함된 Revision으로 복구되어 `InvalidImageName`이 발생할 수 있었다.

현재는 Manifest를 적용하기 전에 Commit SHA를 치환하여 다음과 같은 Revision만 생성하도록 개선하였다.

```text
Revision A → frontend:3d23396a
Revision B → frontend:f459b8c8
```

이를 통해 정상 이미지 Revision 간 Rollback이 가능하다.

---

## 12. RDS Endpoint 동적 주입

개발 환경은 Terraform `destroy / apply`를 반복하기 때문에 RDS Endpoint가 재생성될 수 있다.

따라서 실제 RDS Endpoint를 Git에 하드코딩하지 않는다.

Git Repository에는 다음과 같이 Placeholder 형태를 유지한다.

```text
<RDS_HOST>
```

현재 실제 Endpoint는 GitLab CI/CD Variable을 통해 전달한다.

```text
RDS_HOST
```

`deploy.sh`는 배포 시 다음 형식으로 `DB_URL`을 생성한다.

```bash
DB_URL="jdbc:postgresql://${RDS_HOST}:5432/deflow_db"
```

그리고 Kubernetes ConfigMap을 동적으로 생성한다.

```bash
kubectl create configmap backend-config \
  -n "$NAMESPACE" \
  --from-literal=DB_URL="jdbc:postgresql://${RDS_HOST}:5432/deflow_db" \
  --from-literal=JWT_EXPIRATION="3600000" \
  --from-literal=SERVER_PORT="8080" \
  --from-literal=SPRING_PROFILES_ACTIVE="dev" \
  --dry-run=client -o yaml | kubectl apply -f -
```

`RDS_HOST`가 없는 상태에서는 잘못된 DB 주소로 배포되는 것을 방지하기 위해 Pipeline을 즉시 중단한다.

```bash
: "${RDS_HOST:?RDS_HOST CI/CD variable is required}"
```

---

## 13. Frontend API 환경변수

Frontend는 Ingress를 통해 Backend API에 접근한다.

API Base URL:

```text
/api
```

Frontend Dockerfile:

```dockerfile
ARG VITE_API_BASE_URL=/api
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}
```

Axios:

```javascript
baseURL: import.meta.env.VITE_API_BASE_URL
```

따라서 로그인 API는 다음 경로로 요청된다.

```text
/api/auth/login
```

배포 후 회원가입, 로그인, 토큰 발급, 프로젝트/작업 생성 및 멤버 관련 주요 기능을 통해 API 연동을 검증한다.

---

## 14. Container Registry 인증

Frontend / Backend 이미지는 Private GitLab Container Registry에 저장된다.

Kubernetes에서는 다음 ImagePullSecret을 사용한다.

```text
gitlab-registry-secret
```

Deployment:

```yaml
imagePullSecrets:
  - name: gitlab-registry-secret
```

GitLab Registry 인증정보가 변경되면 Kubernetes Secret도 갱신해야 한다.

Registry 인증이 유효하지 않을 경우 다음 상태가 발생할 수 있다.

```text
ErrImagePull
ImagePullBackOff
403 Forbidden
```

실제 테스트 과정에서도 GitLab 재생성 이후 기존 Registry 인증정보가 무효화되어 `ImagePullBackOff`가 발생했으며, Registry Secret 갱신 후 정상적으로 Image Pull 및 Deployment가 완료되는 것을 확인하였다.

---

## 15. Rolling Update

Frontend / Backend Deployment는 Rolling Update 방식으로 배포한다.

예:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

새 Pod가 정상적으로 Ready 상태가 될 때까지 기존 정상 Pod를 유지한다.

이를 통해 신규 버전 배포 실패 시에도 기존 Pod를 유지하여 서비스 가용성을 보호한다.

실제 Backend 배포 과정에서 신규 Pod가 DB 설정 오류로 기동되지 않았을 때 기존 Backend Pod가 유지되는 것을 확인하였다.

---

## 16. Rollout Status 확인

`deploy.sh`에서 배포 완료 여부를 자동 확인한다.

Frontend:

```bash
kubectl rollout status deployment/frontend \
  -n devflow \
  --timeout=180s
```

Backend:

```bash
kubectl rollout status deployment/backend \
  -n devflow \
  --timeout=180s
```

두 Deployment의 Rollout이 정상적으로 완료되어야 Deploy Job이 성공한다.

정상 예:

```text
deployment "frontend" successfully rolled out
deployment "backend" successfully rolled out
```

---

## 17. Health Check

Job:

```text
health-check-dev
```

스크립트:

```text
scripts/health-check.sh
```

`deploy-dev`가 성공한 이후 실행한다.

주요 확인 항목:

- Frontend Deployment
- Backend Deployment
- Pod 상태
- Frontend Service
- Backend Service
- Frontend Rollout 상태
- Backend Rollout 상태
- Backend Readiness
- Backend Liveness

Backend Endpoint:

```text
/actuator/health/readiness
/actuator/health/liveness
```

Health Check가 정상적으로 완료되어야 배포가 정상 상태인 것으로 판단한다.

---

## 18. Rollback

Job:

```text
rollback-dev
```

스크립트:

```text
scripts/rollback.sh
```

실제 Deployment의 이전 Revision으로 복구하므로 Manual Job으로 구성한다.

```yaml
when: manual
```

Rollback 흐름:

```text
Rollout History 확인
        ↓
Frontend Rollback
        ↓
Backend Rollback
        ↓
Rollout 상태 확인
        ↓
배포 Image 확인
        ↓
Pod 상태 확인
```

Frontend:

```bash
kubectl rollout undo deployment/frontend -n devflow
```

Backend:

```bash
kubectl rollout undo deployment/backend -n devflow
```

Rollback 이후 실제 이미지 SHA와 Pod 상태를 확인한다.

---

## 19. GitLab Runner

GitLab Runner는 Docker Executor 방식으로 구성한다.

```text
Executor: docker
Default Image: alpine:latest
```

Docker Image Build를 위해 Runner Container에 Docker Socket을 Mount한다.

```toml
volumes = [
  "/cache",
  "/var/run/docker.sock:/var/run/docker.sock"
]
```

이를 통해 GitLab CI Job 내부에서 Host Docker Engine을 이용하여 Frontend / Backend 이미지를 생성한다.

---

## 20. GitLab CI/CD Variables

환경별 값이나 민감한 값은 Git Repository에 직접 저장하지 않는다.

주요 CI/CD Variable 예:

```text
RDS_HOST
AWS 관련 인증/환경 설정
Registry 관련 인증정보
```

Kubernetes 내부 민감 정보는 Secret으로 관리한다.

예:

```text
backend-secret
gitlab-registry-secret
grafana-admin
```

다음 정보는 Git에 직접 저장하지 않는다.

- DB Password
- JWT Secret
- Registry Token
- Access Token
- AWS Secret Key

---

## 21. Branch 전략

| Branch | 역할 |
|---|---|
| `develop` | 개발 통합 브랜치 |
| `feature/*` | 기능별 개발 브랜치 |
| `feature/devops` | CI/CD 및 운영 자동화 개발 |

현재 DevOps 검증 과정에서는 다음 브랜치를 대상으로 Deploy Job을 허용한다.

```text
feature/devops
develop
```

실제 Deployment Job은 Manual 방식으로 실행하여 의도하지 않은 자동 배포를 방지한다.

---

## 22. 배포 실패 대응

### Build 실패

주요 원인:

```text
Compile Error
Dependency Error
Frontend Build Error
```

조치:

```text
Job Log 확인
→ 코드 또는 Dependency 수정
→ 다시 Pipeline 실행
```

---

### Test 실패

주요 원인:

```text
Backend Unit Test 실패
```

조치:

```text
Test Log 확인
→ 코드 또는 Test 수정
→ Pipeline 재실행
```

Test 실패 시 Image / Deploy 단계로 진행하지 않는다.

---

### Registry Push / Pull 실패

주요 증상:

```text
403 Forbidden
ErrImagePull
ImagePullBackOff
```

확인:

```bash
kubectl describe pod <POD_NAME> -n devflow
```

조치:

```text
GitLab Registry 인증 확인
→ Deploy Token 확인
→ gitlab-registry-secret 갱신
→ Deployment 재배포
```

---

### Backend DB 연결 실패

주요 증상:

```text
CrashLoopBackOff
JDBCConnectionException
UnknownHostException
```

확인:

```bash
kubectl logs <BACKEND_POD> -n devflow
```

주요 확인 항목:

```text
RDS_HOST
DB_URL
backend-config
backend-secret
RDS 상태
```

---

### Deploy / Rollout 실패

확인:

```bash
kubectl get pods -n devflow
kubectl get deployment -n devflow
kubectl describe pod <POD_NAME> -n devflow
kubectl logs <POD_NAME> -n devflow
```

필요 시 Manual Rollback을 수행한다.

---

## 23. 실제 검증 결과

현재까지 다음 Pipeline 기능을 실제 EKS 환경에서 검증하였다.

- [x] GitLab Runner 동작
- [x] Docker Executor 동작
- [x] Docker Socket Mount
- [x] Frontend Build
- [x] Backend Build
- [x] Backend Unit Test
- [x] Frontend Docker Image Build
- [x] Backend Docker Image Build
- [x] GitLab Container Registry Push
- [x] Commit SHA 기반 Image Tag
- [x] AWS IAM 인증
- [x] EKS Cluster 연결
- [x] kubectl 접근
- [x] Kubernetes Manifest 적용
- [x] RDS Endpoint 동적 주입
- [x] Registry Private Image Pull
- [x] Frontend Rolling Update
- [x] Backend Rolling Update
- [x] Rollout Status 확인
- [x] Health Check
- [x] Rollback 실행 및 Revision 복구
- [x] 배포 후 Frontend / Backend Pod 정상 상태 확인
- [x] `/api` 기반 Frontend ↔ Backend API 연동 확인

---

## 24. Pipeline 운영 시 주의사항

현재 개발 환경은 비용 절감을 위해 Terraform `destroy / apply`를 반복하여 인프라를 재생성할 수 있다.

GitLab 및 RDS가 재생성될 경우 다음 항목을 다시 확인해야 한다.

```text
GitLab root 인증
Personal Access Token
GitLab Runner 등록 상태
Runner Docker Socket Mount
GitLab CI/CD Variable
RDS_HOST
Registry Deploy Token
gitlab-registry-secret
Container Registry Image
```

특히 RDS Endpoint는 재생성 시 변경될 수 있으므로 `RDS_HOST`를 최신 값으로 갱신해야 한다.

GitLab Registry가 재생성되는 경우 기존 Registry Token이 무효화될 수 있으므로 Kubernetes `gitlab-registry-secret`도 확인해야 한다.

---

## 25. 향후 개선 계획

현재 프로젝트에서는 GitLab CI/CD 기반 CI/CD Pipeline을 구현하였다.

향후 다음 기능을 추가하여 Pipeline을 확장할 수 있다.

- SonarQube 기반 Code Quality Gate
- Trivy 기반 Container Image 취약점 검사
- Frontend / Backend Integration Test
- E2E Test 자동화
- Terraform Pipeline 구성
- Terraform Output 기반 RDS Endpoint 자동 주입
- Runner 자동 등록 및 초기화
- GitLab 설정 영속화
- Slack / Discord Pipeline 알림
- 자동 Rollback 정책
- Helm 기반 Kubernetes 배포
- Argo CD 기반 GitOps
- Secret Manager / External Secrets 연계
- Production 환경 승인 단계

---

## 26. 기대 효과

본 CI/CD Pipeline을 통해 다음 효과를 기대할 수 있다.

- 개발자의 반복적인 Build / Deploy 작업 감소
- 동일한 절차를 통한 배포 표준화
- Commit과 실제 배포 Image 간 추적성 확보
- 테스트 실패 코드의 배포 방지
- Kubernetes Rolling Update를 통한 안정적인 배포
- 배포 후 상태 자동 검증
- 장애 발생 시 빠른 원인 파악
- Revision 기반 Rollback 지원
- 환경변수 및 Secret 분리를 통한 설정 관리 개선
- 팀원 간 동일한 배포 절차 유지