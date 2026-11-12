# Backend 배포 설정

| 항목 | 내용 |
|---|---|
| 대상 | DevFlow Backend (Spring Boot 3.5, Java 21) — 온프렘 kubeadm `dev`, AWS EKS `prod` (https://devflowlab.net) |
| 기준 코드 | `develop` f9e5be2 (2026-11-12 최종), `backend/src/main/resources/application*.yml`, `helm/devflow`, `gitops/values/aws-dev.yaml` |
| 작성 | @alberione1110 (2026-10-19 작성, 2026-11-12 최종 갱신) · 온프렘 매니페스트는 @cheesemango1 ([ON1 온프레미스 설계](ON1‐Onprem‐Design)), AWS Helm·GitOps는 @KimMinHo-02 |
| 관련 | [Backend API 구현 목록](Backend-API-구현-목록) 14장(프로젝트별 클라우드 연결) · [배포 가이드](배포-가이드) |

> ⚠️ 이 문서에는 **변수 이름과 형식만** 적습니다. 실제 값(비밀번호, 토큰, 키)은 Kubernetes Secret과 GitHub Secrets에만 넣고 Wiki·이슈·채팅·커밋에 남기지 않습니다. 값이 노출되면 커밋을 되돌리는 대신 **즉시 폐기하고 다시 발급**합니다.

---

## 1. 환경변수

### 1.1 필수 (없으면 앱이 시작되지 않음)
| 변수 | 넣는 곳 | 값 형식 / 예시 | 설명 |
|---|---|---|---|
| `SPRING_PROFILES_ACTIVE` | ConfigMap | `dev` (온프렘) / `prod` (AWS) | `dev`·`prod`는 DB·JWT 기본값이 없음. 둘의 차이는 DB 연결 풀 크기뿐(`dev` 최대 10·최소 2, `prod` 최대 20·최소 5) → 자원이 적은 온프렘은 `dev`. `local`은 로컬 개발 전용이라 **클러스터에서 쓰지 않음** |
| `DB_URL` | ConfigMap | `jdbc:postgresql://<postgres-svc>.<namespace>.svc.cluster.local:5432/devflow` | DB 이름은 아래 2장에서 만든 이름과 같게 |
| `DB_USERNAME` | **Secret** | 앱 전용 계정 이름 | 관리자(postgres) 계정 사용 금지 |
| `DB_PASSWORD` | **Secret** | — | |
| `JWT_SECRET` | **Secret** | 32자 이상 임의 문자열 (`openssl rand -base64 48`) | 바꾸면 모든 사용자가 다시 로그인 |
| `TZ` | Deployment env | `Asia/Seoul` | 컨테이너 시간대. 저장·응답 시각 기준은 앱이 서울로 고정하지만 로그 시각을 맞추기 위해 설정 |

### 1.2 운영 연동 (없어도 뜨지만 해당 기능이 꺼짐)
| 변수 | 넣는 곳 | 기본값 | 설명 |
|---|---|---|---|
| `DEVFLOW_ENCRYPTION_KEY` | **Secret** | (비면 JWT_SECRET에서 파생) | 프로젝트가 등록한 Prometheus 토큰 암호화 키. **base64 32바이트** (`openssl rand -base64 32`). 바꾸면 저장된 Prometheus 토큰을 다시 입력해야 함 → 처음부터 따로 두는 것 권장 |
| `CACHE_TYPE` | ConfigMap | `memory` | `memory`(Pod별) / `redis`(Pod 간 공유). 레플리카가 2개 이상이면 `redis` 권장 |
| `REDIS_HOST` | ConfigMap | `localhost` | `CACHE_TYPE=redis`일 때. 예: `<redis-svc>.<namespace>.svc.cluster.local` |
| `REDIS_PORT` | ConfigMap | `6379` | |
| `REDIS_PASSWORD` | **Secret** | (없음) | Redis 인증을 켰으면 필수 |
| `GITHUB_TOKEN` | **Secret** | (없음) | 저장소 연결(G1)·파이프라인(C1) 조회. **AWS에서는 사실상 필수**: 없으면 NAT 게이트웨이 IP 하나로 시간당 60회 제한에 걸려 CI/CD 화면이 `502 EXTERNAL_API_ERROR`(GitHub 403)로 실패함(2026-11-06 확인). 공개 저장소면 Fine-grained PAT "Public repositories (read-only)"로 충분, 비공개면 Actions·Metadata **읽기만** |
| `GITHUB_WORKFLOW` | ConfigMap | (없음 = 전체) | 특정 워크플로만 볼 때 파일 이름 (예: `ci.yml`) |
| `DEVFLOW_CLOUD_ALLOW_PRIVATE_NETWORK` | ConfigMap | `true` | 프로젝트가 사설망 Prometheus 주소(클러스터 내부 주소 포함)를 등록할 수 있는지. **온프렘·AWS 모두 `true`**: EKS 내부 Prometheus와 온프렘 연결용 Tailscale Egress Service가 모두 ClusterIP(사설 주소)라 `false`면 환경 등록이 막힘(#76, #87). 메타데이터(169.254.169.254)·루프백·링크 로컬은 이 값과 상관없이 항상 차단 |
| `DEVFLOW_AWS_PRINCIPAL_ARN` | ConfigMap | (없음) | AWS에서 Backend가 쓰는 IAM(IRSA) 역할 ARN. 설정 > 클라우드 연결의 "신뢰 정책에 넣을 값"에 표시. **Helm은 `backend.serviceAccount.roleArn` 하나로 ServiceAccount annotation과 이 값을 함께 넣음**(`irsa.roleArn` 아님). 온프렘은 비워 둠 |
| `ATTACHMENT_STORAGE` | ConfigMap | `memory` | 첨부파일 저장소 `memory` / `local` / `s3`. 기본값 `memory`는 테스트용(Pod 재시작 시 사라지고 Pod 간 공유 안 됨). **AWS는 `s3`**, 온프렘은 `local` + PVC. 레플리카 2개 이상에서 `memory`·PVC 없는 `local`을 쓰면 다른 Pod에서 다운로드 실패 |
| `ATTACHMENT_S3_BUCKET` / `ATTACHMENT_S3_REGION` | ConfigMap | (없음) | `s3`일 때 필수. #59 `attachment-storage` 모듈 출력값. Backend IRSA에 버킷 `/*` 대상 `s3:PutObject`·`s3:GetObject`·`s3:DeleteObject` |
| `ATTACHMENT_LOCAL_DIR` | ConfigMap | (없음) | `local`일 때 저장 경로. 온프렘에서 재시작 후에도 남기려면 PVC를 마운트하고 그 경로로 (읽기 전용 루트 파일시스템이면 필수) |
| `ATTACHMENT_MAX_FILE_SIZE` (또는 `ATTACHMENT_MAX_FILE_SIZE_MB`) | ConfigMap | `10MB` | 업로드 크기 제한. 앞단 프록시(Nginx `client_max_body_size` 등)도 이보다 크게. 업무당 개수는 `ATTACHMENT_MAX_PER_TASK`(기본 20) |
| `DEPLOY_WEBHOOK_TOKEN` | **Secret** | (없음 = 거절) | 서버 공용 배포 기록 토큰(운영자용). **보통은 화면에서 발급한 프로젝트 토큰을 CI에 넣으므로 비워도 됨** |
| `ALERTMANAGER_WEBHOOK_TOKEN` | **Secret** | (없음 = 거절) | 서버 공용 Alertmanager 토큰(운영자용). 위와 같음 |

### 1.3 선택 (기본값으로 충분)
| 변수 | 기본값 | 설명 |
|---|---|---|
| `SERVER_PORT` | `8080` | 바꾸면 Service·Probe 포트도 함께 변경 |
| `JWT_EXPIRATION` | `3600000` | 로그인 유지 시간(ms, 1시간) |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:3000` | Frontend와 Backend를 **같은 도메인의 `/api`로** 서비스하면 필요 없음. 다른 도메인에서 직접 호출할 때만 쉼표로 나열 |
| `FRONTEND_BASE_URL` | `http://localhost:3000` | 소셜 로그인 후 돌아갈 주소. AWS는 `https://devflowlab.net` |
| `INCIDENT_AUTO_RESOLVE_AFTER` | `30m` | 확인된 장애가 알림 해제 후 이 시간 동안 다시 울리지 않으면 자동 해결 |
| `JAVA_TOOL_OPTIONS` | — | `-XX:MaxRAMPercentage=60.0` 권장 (메모리 limit의 60%를 힙으로) |

### 1.4 소셜 로그인
| 변수 | 넣는 곳 | 설명 |
|---|---|---|
| `GITHUB_OAUTH_CLIENT_ID` / `GITHUB_OAUTH_CLIENT_SECRET` | ConfigMap / **Secret** | GitHub OAuth App. 콜백: `{FRONTEND_BASE_URL}/login/oauth2/code/github` |
| `GOOGLE_OAUTH_CLIENT_ID` / `GOOGLE_OAUTH_CLIENT_SECRET` | ConfigMap / **Secret** | Google OAuth 클라이언트. 콜백: `{FRONTEND_BASE_URL}/login/oauth2/code/google` |

AWS에 등록한 콜백 주소는 `https://devflowlab.net/login/oauth2/code/github`, `https://devflowlab.net/login/oauth2/code/google`입니다. 도메인이 바뀌면 GitHub OAuth App과 Google 클라이언트의 콜백 주소도 함께 바꿔야 합니다(`redirect_uri` 오류). Google은 `localhost` 외에는 https 주소만 허용하므로 온프렘(http)에서는 Google 로그인을 확인할 수 없습니다.

비어 있는 제공자는 꺼진 상태로 뜨고, 버튼을 누르면 `/oauth/callback?error=oauth_failed`로 돌아옵니다(정상 동작).

### 1.5 넣지 않는 변수
- `GITHUB_API_URL`, `GITHUB_OAUTH_*_URI`는 CI 스모크 테스트(WireMock)용입니다. 클러스터에서는 설정하지 않습니다.
- `DEVFLOW_ENV`, `PROMETHEUS_URL*`, `AWS_*`, `K8S_NAMESPACE`는 **더 이상 읽지 않습니다**(PR #31). 환경·Prometheus 주소·AWS 역할은 DevFlow 화면(설정 > 클라우드 연결)에서 프로젝트마다 등록합니다. 남아 있으면 지워도 됩니다.

### 1.6 예시 (이름만, 값은 Secret 생성 시 직접 입력)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: devflow
data:
  SPRING_PROFILES_ACTIVE: "dev"
  DB_URL: "jdbc:postgresql://<postgres-svc>.<namespace>.svc.cluster.local:5432/devflow"
  CACHE_TYPE: "redis"
  REDIS_HOST: "<redis-svc>.<namespace>.svc.cluster.local"
  REDIS_PORT: "6379"
  DEVFLOW_CLOUD_ALLOW_PRIVATE_NETWORK: "true"
  TZ: "Asia/Seoul"
```
```bash
# Secret은 파일로 커밋하지 않고 명령으로 직접 만든다 (값은 셸 기록에 남지 않게 read -s 등 사용)
kubectl -n devflow create secret generic backend-secret \
  --from-literal=DB_USERNAME="$DB_USERNAME" \
  --from-literal=DB_PASSWORD="$DB_PASSWORD" \
  --from-literal=JWT_SECRET="$JWT_SECRET" \
  --from-literal=DEVFLOW_ENCRYPTION_KEY="$DEVFLOW_ENCRYPTION_KEY" \
  --from-literal=REDIS_PASSWORD="$REDIS_PASSWORD" \
  --from-literal=GITHUB_TOKEN="$GITHUB_TOKEN"
```
> 2차 `k8s/backend/configmap.yaml`의 `DB_URL`은 DB 이름이 `deflow_db`(오타)였습니다. **AWS RDS는 Terraform 기본값(`terraform/environments/dev/variables.tf`)이 `deflow_db`라 AWS에서는 그대로 `deflow_db`를 씁니다.** 이름을 바꾸려면 Terraform과 `gitops/values/aws-dev.yaml`을 함께 바꿔야 합니다.

### 1.7 AWS(EKS) 값 정리 — Helm `gitops/values/aws-dev.yaml`
| 구분 | 값 | 비고 |
|---|---|---|
| 프로필 | `SPRING_PROFILES_ACTIVE=prod` | DB 풀 최대 20 (레플리카 2~4 × 20 ≤ RDS 연결 수 확인) |
| DB | `jdbc:postgresql://<RDS_HOST>:5432/deflow_db` | `<RDS_HOST>`는 Argo CD 배포 시 GitOps 저장소에서 주입 |
| 도메인 | `FRONTEND_BASE_URL`, `CORS_ALLOWED_ORIGINS` = `https://devflowlab.net` | CloudFront → `/api`는 ALB → EKS |
| 캐시 | `CACHE_TYPE=memory` | AWS에는 Redis 없음 |
| 클라우드 연결 | `DEVFLOW_CLOUD_ALLOW_PRIVATE_NETWORK=true`, `backend.serviceAccount.roleArn` | roleArn → IRSA annotation + `DEVFLOW_AWS_PRINCIPAL_ARN` |
| 첨부 | `ATTACHMENT_STORAGE=s3`, `ATTACHMENT_S3_BUCKET`, `ATTACHMENT_S3_REGION=ap-northeast-1` | IRSA 역할에 버킷 한정 Get/Put/Delete |
| 소셜 로그인 | `GITHUB_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_ID` | Client ID는 비밀값 아님, Secret은 `backend-secret` |
| Secret (`backend-secret`) | `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`, `DEVFLOW_ENCRYPTION_KEY`, `GITHUB_OAUTH_CLIENT_SECRET`, `GOOGLE_OAUTH_CLIENT_SECRET`, `GITHUB_TOKEN` | 값은 담당자가 `kubectl`로 직접 입력. ConfigMap·Secret을 바꾼 뒤 `kubectl -n devflow rollout restart deployment backend` |

배포 후에는 `node scripts/aws-api-check.mjs`(기본 대상 `https://devflowlab.net`)로 로그인·업무·첨부(S3)·권한·클라우드 연결·토큰·배포 기록·장애 처리를 한 번에 확인합니다. 실행할 때마다 테스트 계정(`apicheck-*@devflow.test`)과 테스트 프로젝트가 새로 생기며, 업무·첨부는 마지막에 지웁니다. 2026-11-05 결과: 48개 중 46개 통과, 실패 2건(첨부 S3 미적용, 주체 ARN 비어 있음)은 GitOps 값 수정 후 해결.

---

## 2. DB (PostgreSQL)

### 2.1 앱 전용 계정과 권한
앱은 시작할 때 Flyway로 테이블을 직접 만들고 바꿉니다. 그래서 앱 계정에 **public 스키마에 테이블을 만들 권한**이 필요합니다. 아래 둘 중 하나면 됩니다. **온프렘은 A로 구성했고 V1~V7 적용을 확인했습니다(10/19).**

```sql
-- 관리자 계정으로 1회 실행 (비밀번호는 Secret과 같은 값, 이 문서에 적지 않음)
CREATE ROLE devflow_app LOGIN PASSWORD '<Secret 값>';   -- superuser 아님

-- A. 최소 권한 (온프렘 현재 구성)
CREATE DATABASE devflow;
GRANT CONNECT ON DATABASE devflow TO devflow_app;
\c devflow
GRANT USAGE, CREATE ON SCHEMA public TO devflow_app;   -- PostgreSQL 15+는 기본으로 없음

-- B. 간단한 방법
-- CREATE DATABASE devflow OWNER devflow_app;
```
- 관리자 계정(`postgres`)은 앱에 주지 않습니다. 앱 계정은 다른 DB에 접근할 필요가 없습니다.
- **테이블 소유자는 `devflow_app`이어야 합니다.** Flyway가 만든 테이블은 자동으로 앱 계정 소유가 됩니다. 그런데 백업을 관리자 계정으로 복원하면 테이블이 `postgres` 소유가 되어, 다음 마이그레이션(V8~)의 `ALTER TABLE`이 권한 오류로 실패하고 앱이 뜨지 않습니다.
  - 복원 시: `pg_restore --no-owner --role=devflow_app …` 또는 앱 계정으로 복원
  - 확인: `\dt` 결과의 Owner가 모두 `devflow_app`

### 2.2 Flyway 동작
| 상황 | 동작 |
|---|---|
| 빈 DB (첫 배포) | V1~V7을 순서대로 적용하고 `flyway_schema_history`에 7건 기록 |
| 이미 적용된 DB (재배포) | 새 버전만 적용, 없으면 아무것도 하지 않음 |
| 테이블은 있는데 이력이 없는 DB (2차 DB 등) | V1을 기준선으로 등록하고 V2부터 적용 (`baseline-on-migrate`) |
| 마이그레이션 실패·권한 부족 | **앱이 시작되지 않음** (Hibernate는 스키마 검증만 함) → Pod 로그에서 `Flyway`·`ERROR` 확인 |

```bash
# 적용 확인
kubectl -n <ns> exec -it <postgres-pod> -- psql -U devflow_app -d devflow \
  -c "select version, description, success from flyway_schema_history order by installed_rank;"
```
- 레플리카 여러 개가 동시에 떠도 Flyway가 DB 잠금으로 한 Pod만 적용합니다.
- 운영 DB의 스키마를 손으로 고치지 않습니다. 변경은 새 마이그레이션 파일(V8~)로만 합니다.

### 2.3 롤백과 스키마 호환
- Flyway는 앞으로만 적용하고 되돌리지 않습니다. **Git으로 앱을 이전 버전으로 롤백해도 DB는 최신 스키마 그대로입니다.**
- 현재 V1~V7은 테이블·컬럼 **추가만** 하므로 이전 앱 버전과 충돌하지 않습니다 → 앱 롤백만으로 안전합니다.
- 앞으로 컬럼 삭제·이름 변경이 필요하면 "추가 → 앱 배포 → 다음 배포에서 삭제" 두 단계로 나눕니다.

### 2.4 백업·복구 (공동, 10/24)
- 현재 온프렘 DB 데이터는 Worker 01 로컬 디스크에만 있습니다. Pod 재생성 시 데이터 유지는 확인했고, VM·디스크 장애 복구는 미검증입니다.
- 백업·보관은 @cheesemango1, 복구한 DB로 앱 검증(로그인·기존 데이터 조회·`flyway_schema_history` 7건)은 @alberione1110이 맡습니다. 절차는 [장애 시나리오](장애-시나리오)에 기록합니다.

---

## 3. Redis (캐시)

| 항목 | 내용 |
|---|---|
| 용도 | **외부 조회 결과 캐시만** 저장: Prometheus 응답(약 10초), GitHub Actions 응답, 환경 카드의 마지막 수집 성공 시각. 로그인·세션·업무 데이터는 저장하지 않음 |
| 키 | `devflow:ext:` 접두사 |
| `memory`와 차이 | `memory`는 Pod마다 따로 캐시 → 레플리카가 여럿이면 같은 조회를 Pod마다 반복. `redis`는 Pod 간 공유 |
| Redis 장애 시 | 0.5초 타임아웃 후 **캐시 없이 직접 조회**하고 경고 로그(`redis cache ... failed (ignored)`)만 남김. API는 정상 응답, health에도 영향 없음 (Redis health 체크 꺼 둠) |
| 재시작 | 데이터가 비어도 문제없음 (다음 조회에서 다시 채움) |

검증 방법 (10/22):
```bash
kubectl -n <ns> exec -it <redis-pod> -- redis-cli -a "$REDIS_PASSWORD" --scan --pattern 'devflow:ext:*'   # 운영 화면 조회 후 키 생성 확인
kubectl -n <ns> scale deploy/<redis> --replicas=0                                                  # Redis 중단
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $TOKEN" https://<도메인>/api/projects/<id>/k8s/pods   # 200 기대
curl -s https://<도메인>/actuator/health/readiness                                                 # UP 기대
```

---

## 4. 헬스체크·종료·리소스

| 항목 | 값 | 비고 |
|---|---|---|
| 포트 | `8080` (이름 `http`) | |
| startupProbe | `GET /actuator/health/liveness`, period 5s, failureThreshold 36 | 첫 기동(Flyway 포함) 최대 3분 대기. 온프렘은 10s × 30(5분)으로 구성 — 더 넉넉하므로 그대로 사용 |
| livenessProbe | `GET /actuator/health/liveness`, period 20s, failureThreshold 3 | 앱이 멈췄을 때만 재시작 |
| readinessProbe | `GET /actuator/health/readiness`, period 10s, failureThreshold 3 | 실패하면 트래픽에서 제외 |
| 지표 | `GET /actuator/prometheus` | Prometheus scrape 대상. `job` 이름을 DevFlow 클라우드 연결의 `metricsJob`과 맞춤 |
| 종료 | 처리 중 요청을 최대 20초 마치고 종료 (graceful) | `terminationGracePeriodSeconds`는 **30 이상** 유지 |
| 리소스 (2차 기준) | requests cpu 250m / memory 512Mi, limits cpu 1000m / memory 1Gi | PC 메모리가 부족하면 limits memory 768Mi까지 낮출 수 있음 (`MaxRAMPercentage=60` 유지) |

- 헬스체크는 앱 자체 상태만 봅니다(DB·Redis 연결은 포함하지 않음). DB가 잠깐 끊겨도 Pod를 재시작하지 않고, 해당 요청만 오류가 납니다.
- `/actuator/health/**`, `/actuator/prometheus`, `/swagger-ui/**`는 인증 없이 열려 있습니다. **외부 Ingress에는 `/actuator/health`만** 노출하고 `/actuator/prometheus`는 클러스터 내부에서만 수집하는 것을 권장합니다.

---

## 5. Ingress 경로
| 경로 | 대상 | 비고 |
|---|---|---|
| `/api` | Backend:8080 | 경로 그대로 전달 (prefix 제거하지 않음) |
| `/oauth2`, `/login/oauth2` | Backend:8080 | 소셜 로그인 시작·콜백 |
| `/actuator/health` | Backend:8080 | 선택 (외부 상태 확인용) |
| `/` | Frontend | 나머지 전부 |

- Ingress 뒤에서 원래 주소(https·도메인)를 알 수 있도록 Backend가 `X-Forwarded-*` 헤더를 반영합니다(Traefik 기본 전달). 소셜 로그인 콜백 주소 계산에 필요합니다.
- `/api/webhooks/*`(배포 기록, Alertmanager)는 토큰으로 보호됩니다. Alertmanager는 가능하면 클러스터 내부 Service 주소로 호출합니다.

---

## 6. 배포 후 확인 (순서대로)

| # | 확인 | 기대 결과 |
|---|---|---|
| 1 | `kubectl -n <ns> get pods -l app=backend` | `Running`, `READY 1/1` |
| 2 | Pod 로그 | `Successfully applied N migrations` 또는 `Schema "public" is up to date`, `Started DevflowApplication` · `ERROR` 없음 |
| 3 | `GET /actuator/health/readiness` | `{"status":"UP"}` |
| 4 | `POST /api/auth/signup` → `POST /api/auth/login` → `GET /api/users/me` | 200, accessToken 발급 |
| 5 | `POST /api/projects` → `POST /api/projects/{id}/tasks` → `PATCH …/tasks/{taskId}/status` | 201·200 |
| 6 | 인증 없이 `GET /api/users/me` | 401 `UNAUTHORIZED` (JSON) |
| 7 | 화면 설정 > 클라우드 연결: 환경 `dev` 등록 → 연결 확인 | Prometheus `OK` |
| 8 | `GET /api/projects/{id}/k8s/pods` | 200, 실제 Pod 목록 |
| 9 | 설정 > Webhook 토큰 발급 → CI에서 `POST /api/webhooks/deployments` | 200 → 배포 이력(D1)에 표시 |
| 10 | Alertmanager 테스트 알림 | 장애 목록(I1)에 표시 |

```bash
B=https://<도메인>   # 또는 kubectl port-forward svc/<backend-svc> 8080:8080 후 http://localhost:8080
curl -fsS $B/actuator/health/readiness
curl -fsS -X POST $B/api/auth/signup -H 'Content-Type: application/json' -d '{"email":"check@devflow.dev","password":"<임시 비밀번호>","name":"점검"}'
TOKEN=$(curl -fsS -X POST $B/api/auth/login -H 'Content-Type: application/json' -d '{"email":"check@devflow.dev","password":"<임시 비밀번호>"}' | jq -r .data.accessToken)
curl -fsS $B/api/users/me -H "Authorization: Bearer $TOKEN"
```
> 1~6은 CI `Compose Up & API Flow`가 PR마다 같은 순서로 확인하는 항목입니다. 7~10은 실제 클러스터에서만 확인할 수 있습니다.

### 앱 로그에서 볼 것
| 로그 | 뜻 | 조치 |
|---|---|---|
| `FlywayException`, `permission denied for schema public` | 앱 계정 권한 부족 | 2.1 권한 부여 |
| `Schema-validation: missing table` | 마이그레이션이 적용되지 않음 | `flyway_schema_history` 확인 |
| `JWT_SECRET` 관련 `Could not resolve placeholder` | Secret 누락 | 1.1 확인 |
| `redis cache ... failed (ignored)` | Redis 연결 실패 (서비스는 정상) | Redis 주소·비밀번호 확인 |
| 운영 API 502 `EXTERNAL_API_ERROR`("Prometheus에 연결할 수 없습니다") / 504 `EXTERNAL_API_TIMEOUT`, 화면 "확인 불가" | 등록한 Prometheus에 접근 불가·응답 지연 | 클라우드 연결 주소·NetworkPolicy·토큰 확인, 연결 확인(CL5) 메시지 참고 |

---

## 7. 운영 화면에 필요한 지표 (Prometheus)

DevFlow 운영 화면은 사용자가 등록한 Prometheus에 아래 지표를 조회합니다. 없는 지표는 해당 칸이 0·`null`·"확인 불가"로 표시됩니다.

| 화면 (API) | 필요한 수집 대상 | 지표 | 필요한 라벨 |
|---|---|---|---|
| Deployment·Pod·HPA (K1·K2·E3), 환경 카드 레플리카 (E1) | **kube-state-metrics** | `kube_deployment_spec_replicas`, `kube_deployment_status_replicas_{available,ready,updated}`, `kube_pod_status_phase`, `kube_pod_container_info`, `kube_pod_container_status_{ready,restarts_total,waiting_reason}`, `kube_pod_created`, `kube_horizontalpodautoscaler_*` | `namespace`, `deployment`, `pod` (kube-state-metrics 기본) |
| 노드 (E2) | **kube-state-metrics** + **node-exporter** | `kube_node_info`, `kube_node_role`, `kube_node_status_condition`, `kube_node_created` / `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, `node_memory_MemTotal_bytes` | node-exporter 지표에 **노드 이름 라벨**(기본 `node`, kube_node_info의 `node` 값과 같아야 함). 다른 이름이면 클라우드 연결의 `nodeLabel`에 입력 |
| 모니터링 요약·추이 (O1) | **Backend `/actuator/prometheus`** | `http_server_requests_seconds_{count,sum}`, `process_cpu_usage`, `jvm_memory_{used,max}_bytes` | `job` = 클라우드 연결의 `metricsJob`(기본 `appDeployment` 값, 예 `backend`), `status`, `pod` |
| DB 상태 (E4, 온프렘) | **postgres_exporter** (선택) + kube-state-metrics | `pg_up`, `pg_stat_database_numbackends`, `pg_database_size_bytes` / `kube_cronjob_status_last_successful_time` | 백업 CronJob 이름에 `backup` 포함, 같은 `namespace` |
| 로드밸런서 (E5, 온프렘) | **Traefik 지표** (선택) | `traefik_service_requests_total`, `traefik_service_request_duration_seconds_{sum,count}` | `service`가 `<namespace>-…`로 시작 (Traefik Ingress 기본 형식) |
| 장애 (I1) | **Alertmanager** → DevFlow Webhook | 알림 규칙 라벨 `severity`(warning·critical), annotation `summary`·`current_value`·`threshold`·`unit` | 프로젝트 토큰 사용 시 `devflow_project_id` 불필요, `devflow_env` 권장 |

**최소 구성 (M3 시연에 필요한 것)**: Prometheus + kube-state-metrics + node-exporter + Backend scrape(`job` 이름 지정). 이것만 있으면 K1·K2·E1·E2·E3·O1이 실데이터로 나옵니다. Alertmanager는 장애 시연(I1) 때, postgres_exporter·Traefik 지표는 E4·E5를 보여 줄 때 추가합니다.
- 보관 기간은 O1 최대 범위(24시간) 이상이면 충분합니다(예: `retention 2d`).
- Prometheus는 클러스터 내부 Service로만 열고, DevFlow에는 그 내부 주소를 등록합니다.

## 변경 이력
| 날짜 | 내용 |
|---|---|
| 2026-10-19 | 최초 작성 (M3 온프렘 배포 지원, #37 분담) |
| 2026-10-19 | 온프렘 구성 반영: DB 최소 권한(A안)·복원 시 테이블 소유자 주의, 프로필 차이, 폐지 변수, 7장 필요 지표 |
| 2026-10-27 | 첨부파일 저장소 변수(`ATTACHMENT_*`) 추가 |
| 2026-11-12 | 최종 갱신: AWS 값 정리(1.7), `GITHUB_TOKEN` AWS 필수, `ALLOW_PRIVATE_NETWORK` AWS도 `true`, `serviceAccount.roleArn` → `DEVFLOW_AWS_PRINCIPAL_ARN`, 첨부 기본값 `memory`, 소셜 로그인 콜백(devflowlab.net), RDS DB 이름, 배포 후 API 점검 스크립트 |
