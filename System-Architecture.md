# System Architecture

> **프로젝트:** DevFlow 3차 프로젝트
>
> **기준일:** 2026-11-11
>
> **AWS Region:** ap-northeast-1 (Tokyo)
>
> **서비스 도메인:** https://devflowlab.net
>
> **온프레미스 상세 설계:** [ON1 온프레미스 설계](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/wiki/ON1%E2%80%90Onprem%E2%80%90Design)
>
> 본 문서는 DevFlow 3차 프로젝트의 AWS 인프라, Kubernetes, GitOps, CI/CD 및 온프레미스 연동 구조를 설명합니다.
> 실제 구축·검증 완료 항목과 검증 진행 중인 항목을 구분하여 기록합니다.

---

## 개요

![DevFlow 3차 시스템 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/develop/docs/images/architecture-3rd.png?raw=true)

DevFlow는 **프로젝트 및 업무 관리 기능과 DevOps 배포·운영·모니터링 기능을 통합한 웹 플랫폼**입니다.

2차 프로젝트의 AWS EKS 기반 인프라를 확장하여 3차 프로젝트에서는 다음 구조를 적용했습니다.

- **Frontend:** Amazon S3 + CloudFront 기반 정적 웹 호스팅
- **Backend:** Amazon EKS 기반 Spring Boot 애플리케이션
- **Database:** Amazon RDS PostgreSQL Multi-AZ
- **Storage:** Amazon S3 기반 첨부파일 저장소
- **Networking:** VPC, Public/Private Subnet, ALB, Route 53, ACM
- **CI/CD:** GitHub Actions + GHCR
- **GitOps:** Argo CD + Helm
- **Monitoring:** Prometheus, Grafana 및 Kubernetes 모니터링 구성
- **On-premises:** VirtualBox VM 3대 기반 kubeadm Kubernetes 클러스터
- **Hybrid Connectivity:** Tailscale 기반 AWS ↔ 온프레미스 연결

### 전체 서비스 요청 흐름

```text
사용자
  |
  v
Route 53 (devflowlab.net)
  |
  v
Amazon CloudFront
  |
  +-- / -----------------> Amazon S3 (React Frontend)
  |
  +-- /api/* ------------> Application Load Balancer
  |                               |
  +-- /oauth2/* ----------+        v
  |                         Amazon EKS
  +-- /actuator/health ----+       |
                                  v
                           Spring Boot Backend
                                  |
                   +--------------+--------------+
                   |                             |
                   v                             v
            RDS PostgreSQL                 S3 Attachments
              (Multi-AZ)                   (Backend IRSA)
```

### 설계 목적

1. Frontend와 Backend를 분리하여 운영 및 배포 독립성 확보
2. Terraform을 통한 AWS 인프라 코드화
3. GitHub Actions와 Argo CD를 이용한 GitOps 배포 체계 구축
4. RDS Multi-AZ 및 EKS 다중 Pod 구성으로 가용성 확보
5. AWS와 온프레미스 환경의 통합 운영 및 모니터링
6. 애플리케이션 내부에서 배포·장애·메트릭 정보를 확인하는 통합 운영 환경 구현

---

## 단계별 환경

| 단계 | 환경 | 배포 대상 | 배포 방식 |
|------|------|-----------|-----------|
| 1 | 온프레미스 VirtualBox VM 3대 + kubeadm | dev / 온프레미스 테스트 환경 | GitHub Actions 이미지 빌드 + Argo CD + Kustomize |
| 2 | 2차 프로젝트 AWS EKS 기반 인프라 | AWS 애플리케이션 | GitLab CI/CD + Kubernetes 직접 배포 |
| 3 | 3차 프로젝트 AWS EKS + S3 + CloudFront | production 역할의 AWS 환경 | Terraform + GitHub Actions + GHCR + Argo CD + Helm |

### 1단계 — 온프레미스

- VirtualBox VM 3대 사용
- Control Plane 1대, Worker Node 2대
- kubeadm 및 containerd 기반 Kubernetes
- Calico CNI 사용
- Traefik Ingress 사용
- Frontend 및 Backend 애플리케이션 실행
- PostgreSQL, Redis 운영
- Prometheus 및 Alertmanager 구성
- Argo CD를 통한 GitOps 배포
- Kustomize Overlay 기반 환경 구성

### 2단계 — AWS EKS 기반 2차 프로젝트

- AWS VPC 및 Public/Private Subnet 구성
- Amazon EKS 기반 Frontend/Backend 운영
- GitLab CI/CD를 이용한 이미지 빌드 및 배포
- RDS PostgreSQL 활용
- ALB Ingress를 통한 서비스 제공
- Prometheus/Grafana 기반 모니터링 구성

### 3단계 — AWS 기반 3차 프로젝트

- Frontend를 EKS에서 S3 + CloudFront로 이전
- Backend는 EKS 기반으로 유지
- RDS PostgreSQL Multi-AZ 구성
- S3 기반 첨부파일 저장
- GitHub Actions 및 GHCR 기반 CI/CD 전환
- Argo CD 및 Helm 기반 GitOps 배포
- Route 53 및 ACM을 통한 사용자 지정 도메인 HTTPS 구성
- Tailscale 기반 온프레미스 모니터링 연동 확대

**현재 최종 시연의 AWS 환경은 3단계 구성을 사용합니다.**

---

## 네트워크 구조

### AWS VPC

- Region: `ap-northeast-1`
- VPC CIDR: `10.0.0.0/16`
- Availability Zone: 2개 AZ
- Public, Private Application, Private DB Subnet으로 분리

| 네트워크 영역 | AZ-A | AZ-B | 주요 리소스 |
|-------------|------|------|-------------|
| Public Subnet | 10.0.1.0/24 | 10.0.2.0/24 | ALB, NAT Gateway 등 |
| Private Application Subnet | 10.0.10.0/24 | 10.0.11.0/24 | EKS Worker Node |
| Private DB Subnet | 10.0.20.0/24 | 10.0.21.0/24 | RDS PostgreSQL |

### 외부 서비스 접근

```text
Internet
   |
   v
Route 53
   |
   v
CloudFront (HTTPS)
   |
   +-- S3 Frontend
   |
   +-- ALB Origin
          |
          v
      EKS Backend
          |
          v
      RDS PostgreSQL
```

### 주요 도메인

| 도메인 | 역할 |
|--------|------|
| `devflowlab.net` | 사용자 서비스 접속 주소 |
| `origin.devflowlab.net` | CloudFront Backend Origin |
| `d328iba7tkeu6j.cloudfront.net` | CloudFront 기본 도메인 |

### 주요 통신 포트

| 통신 구간 | 포트 | 목적 |
|----------|------|------|
| 사용자 → CloudFront | TCP 443 | HTTPS |
| CloudFront → ALB | TCP 443 | Backend HTTPS |
| ALB → Backend | TCP 8080 | Spring Boot |
| Backend → RDS | TCP 5432 | PostgreSQL |
| EKS → 온프레미스 Prometheus | TCP 9090 | 모니터링 지표 조회 |

EKS Worker Node와 RDS는 Private Subnet에 배치하여 인터넷에서 직접 접근하지 않도록 설계했습니다.

### CloudFront 라우팅

| 경로 | 대상 |
|------|------|
| `/` 및 정적 파일 | S3 Frontend |
| `/api` | ALB Backend |
| `/api/*` | ALB Backend |
| `/actuator/health` | ALB Backend |
| `/oauth2/*` | ALB Backend |
| `/login/oauth2/*` | ALB Backend |

---

## 컴퓨트

### AWS EKS

- Cluster: `devflow-dev-eks`
- Kubernetes: EKS 관리형 클러스터
- Worker Node: 2대 Ready 확인
- Application Namespace: `devflow`
- Backend: Spring Boot
- Backend Deployment: 기본 Replica 2개
- Backend HPA: 최소 2개, 최대 4개, CPU 목표 70%

Backend Pod는 Kubernetes Deployment로 관리하며, RollingUpdate를 통해 애플리케이션을 배포합니다.

### Kubernetes 구성 요소

| 구성 요소 | 역할 |
|----------|------|
| EKS Control Plane | Kubernetes 제어 영역 |
| Managed Worker Nodes | 애플리케이션 및 시스템 Pod 실행 |
| AWS Load Balancer Controller | ALB Ingress 관리 |
| ExternalDNS | 지정된 DNS 레코드 관리 |
| Argo CD | GitOps 기반 리소스 동기화 |
| Metrics Server | Pod 및 Node 리소스 메트릭 |
| HPA | Backend Pod 수 자동 조절 |
| Tailscale Operator | 온프레미스 사설망 Egress Proxy 관리 |

### 온프레미스 Kubernetes

| 노드 | 역할 | 주요 구성 |
|------|------|-----------|
| Control Plane | Kubernetes API 및 etcd | kubeadm Control Plane |
| Worker 01 | 애플리케이션 및 데이터 | Backend, PostgreSQL, 첨부파일 |
| Worker 02 | 애플리케이션 및 모니터링 | Frontend, Redis, Prometheus, Alertmanager |

온프레미스 클러스터는 단일 물리 PC의 VirtualBox VM 3대로 구성됩니다.

온프레미스 앱은 AWS와 달리 Kustomize 기반으로 배포하며, Argo CD의 수동 Sync 방식을 사용합니다.

---

## 데이터 계층

### Amazon RDS PostgreSQL

- 데이터베이스: PostgreSQL
- 배포 방식: Multi-AZ DB Instance
- 접근 방식: Private Subnet 기반
- 애플리케이션 연결: JDBC / Spring Data JPA
- Backend 포트: 5432

Multi-AZ 구성으로 Primary DB 장애 시 Standby DB로 장애 전환할 수 있는 구조입니다.

단, 실제 DB Failover 소요 시간과 애플리케이션 재연결 성능은 별도의 실측 검증이 필요합니다.

### Amazon S3

| 저장소 | 용도 |
|--------|------|
| `devflow-dev-frontend` | Frontend 정적 파일 |
| `devflow-dev-attachment-834922934330` | 사용자 첨부파일 |

Frontend S3 버킷은 CloudFront를 통해 사용자에게 정적 콘텐츠를 제공합니다.

첨부파일은 Backend의 S3 저장 설정과 IAM Role for Service Accounts(IRSA)를 통해 접근합니다.

**Backend S3 설정 검증 결과**

- `ATTACHMENT_STORAGE=s3`
- `ATTACHMENT_S3_BUCKET` 적용 확인
- `ATTACHMENT_S3_REGION=ap-northeast-1`
- Backend Pod 2개 모두 설정 주입 확인
- 실제 첨부파일 업로드·다운로드 E2E는 별도 애플리케이션 검증 대상

### 온프레미스 데이터 계층

- PostgreSQL: 애플리케이션 데이터 저장
- Redis: 캐시 및 내부 데이터 처리
- 첨부파일: Kubernetes 로컬 스토리지/PVC
- 백업: DB 및 첨부파일 백업·복원 절차

온프레미스 데이터 저장소와 AWS RDS/S3는 독립적으로 관리합니다.

---

## 인증

### 사용자 인증

DevFlow Backend는 Spring Security 기반 인증·인가 구조를 사용합니다.

- GitHub OAuth2
- Google OAuth2
- JWT 기반 API 인증
- Spring Security 기반 접근 제어

OAuth 로그인 요청은 CloudFront에서 ALB Backend로 전달됩니다.

### AWS IAM

AWS 계정 및 워크로드 접근은 IAM과 역할 기반 권한으로 관리합니다.

- AWS 사용자 계정 MFA 적용
- GitHub Actions OIDC 기반 AWS Role Assume
- EKS Backend IRSA 적용
- S3 접근 권한을 Backend IAM Role에 부여
- Terraform을 통한 IAM 정책 관리

### GitHub Actions OIDC

GitHub Actions는 장기 AWS Access Key를 저장하는 대신 OIDC를 통해 IAM Role을 사용합니다.

3차 프로젝트에서는 GitHub Immutable OIDC Subject 형식에 맞춰 IAM Trust Policy를 변경했습니다.

- Organization ID 기반 검증
- Repository ID 기반 검증
- GitHub Environment `dev` 조건 사용
- `sts:AssumeRoleWithWebIdentity` 사용

OIDC Trust Policy 수정 이후 Frontend 배포 Workflow 실행 성공을 확인했습니다.

### Backend IRSA

Backend는 다음 IAM Role을 사용합니다.

`devflow-dev-backend-attachments-role`

ServiceAccount `backend-sa`에 해당 IAM Role ARN을 연결합니다.

검증한 항목:

- ServiceAccount `eks.amazonaws.com/role-arn` annotation
- `AWS_ROLE_ARN`
- `AWS_WEB_IDENTITY_TOKEN_FILE`
- `DEVFLOW_AWS_PRINCIPAL_ARN`

두 Backend Pod에서 관련 환경변수 주입을 확인했습니다.

### Tailscale 인증

온프레미스 사설망 연동에는 Tailscale OAuth Client를 사용합니다.

- Operator 인증 태그: `tag:devflow-eks-operator`
- Egress Proxy 기본 태그: `tag:k8s`
- Operator Deployment 1/1 Running 확인

Operator 인증은 성공했으나 Egress Proxy 생성 과정에서 `tag:k8s` 권한 오류가 확인되어 해당 연결은 최종 검증이 필요합니다.

---

## 프론트엔드

### 기술 스택

- React
- TypeScript
- Vite
- Amazon S3
- Amazon CloudFront
- Amazon Route 53
- AWS Certificate Manager

### 정적 웹 호스팅

```text
Frontend Source
      |
      v
GitHub Actions
      |
      v
npm ci / Lint / Build
      |
      v
S3 정적 파일 업로드
      |
      v
CloudFront Cache Invalidation
      |
      v
https://devflowlab.net
```

### 배포 구조

Frontend는 정적 파일을 S3에 업로드하고, CloudFront에서 HTTPS로 제공합니다.

Backend API는 동일 CloudFront 도메인의 경로 기반 라우팅을 통해 ALB로 전달합니다.

### 검증 결과

- GitHub Actions Frontend 배포 성공
- S3 `index.html`, `assets/` 업로드 확인
- CloudFront 기본 도메인 HTTP 200 확인
- Route 53 A Alias 연결 확인
- `https://devflowlab.net/` HTTP 200 확인
- CloudFront를 통한 Backend Health HTTP 200 확인

Frontend 정적 파일 배포 및 도메인 연결은 검증 완료했습니다.

---

## CI/CD

### GitHub Actions

3차 프로젝트에서는 기존 GitLab Runner의 Kubernetes 직접 배포 방식에서 GitHub Actions 기반 CI/CD로 전환했습니다.

### Backend 배포 흐름

```text
GitHub Repository
      |
      v
GitHub Actions
      |
      v
Build / Test
      |
      v
Docker Image Build
      |
      v
GHCR Image Push
      |
      v
GitOps Repository 갱신
      |
      v
Argo CD Sync
      |
      v
Helm Release
      |
      v
Amazon EKS Backend
```

### Frontend 배포 흐름

```text
GitHub Actions
      |
      v
Frontend Build
      |
      v
S3 Sync
      |
      v
CloudFront Invalidation
      |
      v
Frontend HTTPS 제공
```

### GitOps Repository 분리

| 저장소 | 역할 |
|--------|------|
| `likelion-devops-7th-3rd-team02` | 애플리케이션 소스, Helm Chart, Terraform, Workflows |
| `likelion-devops-7th-3rd-team02-gitops` | 실제 배포 values 및 GitOps 변경 이력 |

### Argo CD

- Helm Chart 기반 Kubernetes 리소스 관리
- GitOps values를 이용한 환경별 설정
- 고정된 애플리케이션 Git Revision 사용
- 수동 Sync 및 배포 상태 확인
- `Synced / Healthy` 상태 검증

### 배포 및 롤백

- GitHub Actions를 통한 이미지 빌드·배포 자동화
- GHCR 기반 컨테이너 이미지 버전 관리
- GitOps Repository의 배포 상태 변경
- Argo CD 기반 Kubernetes 리소스 동기화
- GitOps 배포 이력과 이전 이미지 버전을 이용한 롤백 구조

실제 롤백 성공 여부 및 소요 시간은 해당 검증 기록을 기준으로 별도 관리합니다.

---

## IaC (Terraform)

AWS 인프라는 Terraform을 통해 선언적으로 관리합니다.

### 주요 Terraform 모듈

| 모듈 | 역할 |
|------|------|
| `network` | VPC, Subnet, NAT, Routing 구성 |
| `eks` | EKS Cluster 및 Worker Node 관련 리소스 |
| `rds` | RDS PostgreSQL 구성 |
| `frontend-hosting` | S3 Frontend, CloudFront 배포 |
| `application-acm` | HTTPS용 ACM 인증서 관리 |
| `alb-controller-iam` | AWS Load Balancer Controller IAM |
| `external-dns-iam` | ExternalDNS IAM 권한 관리 |
| `attachment-storage` | S3 첨부파일 버킷 및 Backend IAM/IRSA |
| `github-actions-iam` | GitHub Actions OIDC 및 배포 권한 |

### Terraform 관리 영역

- AWS 네트워크
- EKS 및 관련 IAM
- RDS PostgreSQL
- S3 및 CloudFront
- Route 53
- ACM 인증서
- GitHub Actions 배포용 IAM Role
- Backend 첨부파일용 IRSA

### DNS 관리

Frontend 서비스 도메인 `devflowlab.net`의 Route 53 A Alias는 Terraform에서 관리합니다.

- `frontend_dns_takeover`: DNS 레코드 관리 활성화
- `frontend_dns_cutover`: ALB에서 CloudFront로 DNS 대상 전환

DNS 변경 후 `devflowlab.net`의 CloudFront 연결과 HTTPS 200 응답을 확인했습니다.

### 운영 원칙

1. Terraform Plan 확인 후 Apply
2. 기존 운영 리소스의 삭제·재생성 여부 사전 검토
3. IAM Role 및 DNS 변경 범위 최소화
4. 인프라 설정과 애플리케이션 GitOps 배포 분리
5. Secret과 인증 정보는 Git 저장소에 저장하지 않음

---

## 모니터링

### AWS

AWS 환경에서는 Kubernetes 및 애플리케이션 상태를 모니터링합니다.

주요 관측 대상:

- EKS Node 및 Pod 상태
- Backend Deployment 및 HPA
- ALB Target Health
- Spring Boot Actuator
- API 응답 상태
- RDS 상태
- 애플리케이션 로그 및 메트릭

Prometheus/Grafana 등의 관측 구성은 인프라 운영 및 애플리케이션 화면 연동을 위해 사용합니다.

AWS Observability 전체 기능의 최종 E2E 결과는 별도 검증 기록으로 관리합니다.

### 온프레미스

온프레미스에서는 다음을 사용합니다.

- Prometheus
- Alertmanager
- Kubernetes Metrics Server
- 애플리케이션 및 노드 메트릭
- 장애 발생·복구 이벤트

온프레미스의 배포 이력과 장애 알림을 AWS DevFlow로 전달하는 경로는 실제 검증 기록이 있습니다.

### AWS ↔ 온프레미스 연동

```text
AWS EKS Backend
      |
      v
onprem-prometheus.devflow.svc.cluster.local:9090
      |
      v
Tailscale Egress Proxy
      |
      v
Tailscale Network
      |
      v
On-premises Prometheus
```

온프레미스 측 연결 정보:

| 항목 | 값 |
|------|----|
| MagicDNS | `devflow-onprem-prometheus.tailb52713.ts.net` |
| Tailscale IP | `100.88.217.118` |
| Port | TCP 9090 |
| EKS Namespace | `devflow` |
| Egress Service | `onprem-prometheus` |

### 현재 검증 상태

- Tailscale Kubernetes Operator 설치 완료
- Operator `1/1 Running` 확인
- Operator OAuth 인증 정상화
- `onprem-prometheus` Service 생성 시도 확인
- Egress Proxy 생성 과정에서 `tag:k8s` 태그 권한 오류 발생
- Backend → 온프레미스 Prometheus API 연결은 최종 성공 미확인

Egress Proxy가 정상 생성된 후 실제 Prometheus API 응답 및 DevFlow 환경 등록 성공 여부를 검증해야 합니다.

---

## 실측 검증 결과 요약

### 성능 테스트

| 시나리오 | 부하 | 실패율 | p95 응답시간 |
|----------|------|--------|--------------|
| Frontend HTTP 요청 | 부하 테스트 미측정 | 미측정 | 미측정 |
| Backend API 요청 | 부하 테스트 미측정 | 미측정 | 미측정 |
| RDS 연동 API | 부하 테스트 미측정 | 미측정 | 미측정 |
| 동시 사용자 요청 | 부하 테스트 미측정 | 미측정 | 미측정 |

성능 테스트의 실패율과 p95 응답시간은 검증된 측정 자료가 확보된 경우에만 기입합니다.

### 인프라 기능 검증

| 검증 시나리오 | 결과 | 상태 |
|--------------|------|------|
| Terraform GitHub OIDC Trust Policy 변경 | In-place Update | PASS |
| GitHub Actions Frontend 배포 | Workflow Success | PASS |
| Frontend S3 파일 업로드 | index.html 및 assets 확인 | PASS |
| CloudFront 기본 도메인 요청 | HTTP 200 | PASS |
| Route 53 DNS 연결 | CloudFront IP 조회 | PASS |
| devflowlab.net HTTPS 요청 | HTTP 200 | PASS |
| Backend Actuator Health | HTTP 200 / UP | PASS |
| CloudFront → ALB → Backend | HTTP 200 / UP | PASS |
| Argo CD Backend Sync | Synced / Healthy | PASS |
| Backend Deployment | 2/2 Running | PASS |
| Backend S3 환경변수 | 2개 Pod 모두 적용 | PASS |
| Backend IRSA | Role ARN 및 Web Identity 설정 확인 | PASS |
| Tailscale Operator | 1/1 Running | PASS |
| Tailscale Egress Proxy | 태그 권한 오류 확인 | REVISE |
| 온프레미스 Prometheus 최종 조회 | 성공 미확인 | 미완료 |

### 온프레미스 검증

ON1 운영 기록 기준:

- kubeadm 노드 3대 Ready 확인
- Calico 노드 간 통신 확인
- Argo CD 수동 Sync 성공
- PostSync 기반 배포 이력 AWS 전달 확인
- Backend 장애 발생·복구 이벤트 AWS 전달 확인
- PostgreSQL 및 첨부파일 격리 복원 검증
- 데이터 행 및 첨부파일 SHA-256 일치 확인

온프레미스 검증 결과는 [ON1 온프레미스 설계](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/wiki/ON1%E2%80%90Onprem%E2%80%90Design)의 실제 실행·검증 기록을 기준으로 합니다.

---

## 알려진 한계

### 1. 온프레미스 연결 최종 검증 미완료

Tailscale Operator는 정상 실행 중이지만 Egress Proxy 생성 단계에서 태그 권한 오류가 확인되었습니다.

- `tag:k8s` 사용 권한 확인 필요
- Egress Proxy 준비 상태 검증 필요
- 온프레미스 Prometheus TCP 9090 접근 확인 필요
- Backend의 사설망 URL 접근 허용 정책 검토 필요
- DevFlow 환경 등록 및 지표 조회 E2E 검증 필요

### 2. 온프레미스 단일 물리 호스트

온프레미스 환경은 VM 3대를 사용하지만 물리적으로는 단일 PC에서 실행됩니다.

따라서 PC의 전원 장애 또는 호스트 장애가 발생하면 전체 온프레미스 클러스터에 영향을 줄 수 있습니다.

### 3. 온프레미스 Control Plane 단일 구성

Control Plane이 1대이므로 제어 영역에 단일 장애 지점이 존재합니다.

### 4. AWS 완전한 고가용성 검증 미완료

EKS 다중 Pod와 RDS Multi-AZ를 구성했지만 다음 항목은 별도 장애 검증이 필요합니다.

- AZ 장애 상황의 서비스 연속성
- RDS 장애 전환 및 Backend 재연결
- 트래픽 증가 시 HPA 동작 및 응답 성능
- 전체 인프라 복구 소요 시간

### 5. 애플리케이션 E2E 검증 범위

Frontend 정적 파일 제공과 Backend Health는 확인됐지만, 실제 사용자 기능 전체의 E2E 결과는 별도 관리합니다.

- OAuth 로그인
- 프로젝트 및 업무 관리
- S3 첨부파일 업로드·다운로드
- 클라우드 연결
- 통합 모니터링
- 배포 및 롤백 기능

### 6. 교육·시연 목적의 운영 환경

현재 인프라는 DevFlow 3차 프로젝트의 개발 및 최종 시연을 위한 환경입니다.

실제 상용 서비스 수준의 SLA, 장기 백업·복구 정책, 대규모 사용자 부하 대응까지 검증됐다는 의미는 아닙니다.

---

## 참고 자료

- [DevFlow GitHub Repository](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02)
- [DevFlow GitOps Repository](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02-gitops)
- [AWS 인프라 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/wiki/AWS-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
- [ON1 온프레미스 설계](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/wiki/ON1%E2%80%90Onprem%E2%80%90Design)
- [Tailscale Kubernetes Operator](https://tailscale.com/kb/1236/kubernetes-operator)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)