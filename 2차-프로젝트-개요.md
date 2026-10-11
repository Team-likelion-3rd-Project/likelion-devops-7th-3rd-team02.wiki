# DevFlow Wiki

> ⚠️ 이 위키는 현재 진행 중인 **DevFlow 2차 프로젝트**의 내용을 반영합니다.
> 
> 애플리케이션 및 인프라 아키텍처는 개발·통합 과정에서 변경될 수 있으며, 변경사항은 지속적으로 문서에 반영합니다.

---

## 프로젝트 개요

**DevFlow**는 프로젝트 및 업무 관리 기능과 **DevOps 운영 상태를 하나의 환경에서 관리·확인할 수 있도록 구성하는 프로젝트 관리 시스템**입니다.

단순한 프로젝트 관리 서비스 구현에 그치지 않고, **AWS · Kubernetes · GitLab CI/CD · Monitoring 환경을 직접 구축하고 애플리케이션과 통합하는 것**을 주요 목표로 합니다.

### 주요 기능

- 사용자 회원가입 / 로그인
- JWT 기반 인증 및 인가
- 프로젝트 생성 및 관리
- 프로젝트 팀원 등록 및 관리
- 업무(Task) 생성 및 관리
- 업무 담당자 지정 및 상태 변경
- AWS 기반 클라우드 인프라 구축
- Kubernetes 기반 Frontend / Backend 배포
- GitLab CI/CD를 통한 Build / Test / Deploy 자동화
- Prometheus / Grafana 기반 모니터링
- HPA 기반 Auto Scaling
- Health Check 및 Liveness / Readiness Probe 구성

---

## 프로젝트 목표

### 2차 프로젝트

2차 프로젝트에서는 **애플리케이션의 핵심 기능과 DevOps 인프라를 연결하여 실제 배포 가능한 환경을 구축하는 것**을 목표로 합니다.

- Frontend / Backend 기본 기능 구현
- PostgreSQL 기반 데이터베이스 구성
- Docker 기반 애플리케이션 컨테이너화
- AWS 네트워크 환경 구축
- Amazon EKS 기반 Kubernetes 환경 구축
- Self-managed GitLab 구축
- GitLab Runner 구축 및 연결
- GitLab CI/CD Pipeline 구성
- Kubernetes 자동 배포 환경 구축
- Prometheus / Grafana 기반 모니터링
- HPA 및 Health Check 구성
- 배포 및 Rollback 검증

### 3차 프로젝트

3차 프로젝트에서는 2차 프로젝트에서 구축한 환경을 기반으로 **애플리케이션 기능과 DevOps 가시성을 고도화**할 예정입니다.

- 프로젝트 관리 기능 고도화
- 업무 검색 / 필터 / 페이지네이션
- 사용자 및 프로젝트 관리 기능 확장
- CI/CD 상태 시각화
- 배포 상태 및 배포 이력 확인
- Kubernetes 상태 시각화
- 애플리케이션 상태 시각화
- 모니터링 데이터와 프로젝트 관리 기능 연계
- 운영 및 장애 대응 기능 고도화

---

## 현재 진행 상황

| 영역 | 상태 |
| --- | --- |
| 기획 / 기능 요구사항 | 정리 완료 |
| 시스템 아키텍처 | 초안 작성 완료, 세부 구성 조정 중 |
| Backend 개발환경 | Java 21 / Gradle / Spring Boot 환경 구성 완료 |
| Backend DB 연동 | PostgreSQL 연동 완료 |
| Backend 공통 구조 | Response / Exception / Swagger 구성 완료 |
| 회원가입 / 로그인 | 구현 및 동작 검증 완료 |
| JWT 인증 / 인가 | 추가 구현 진행 |
| Project / ProjectMember | 구현 예정 |
| Task 관리 | 구현 예정 |
| Frontend 개발환경 | React + Vite 구성 및 Build 검증 완료 |
| Frontend Docker | Image Build / Container 실행 검증 완료 |
| Backend Docker | Dockerfile 준비 및 검증 예정 |
| AWS / Kubernetes | Terraform 및 EKS 배포 구조 검토 중 |
| GitLab | Self-managed GitLab 구축 예정 |
| GitLab Runner | GitLab 구축 후 등록 예정 |
| CI/CD Pipeline | `.gitlab-ci.yml` 1차 작성 완료, Runner 연동 예정 |
| Monitoring | Prometheus / Grafana 구성 예정 |
| HPA / 운영 검증 | 애플리케이션 배포 이후 진행 예정 |

---

## 시스템 구성

### Application

- **Frontend**
  - React
  - Vite

- **Backend**
  - Java 21
  - Spring Boot
  - Gradle

- **Database**
  - PostgreSQL

### Infrastructure

- AWS
- Terraform
- VPC
- Public / Private Subnet
- Application Load Balancer
- Application Load Balancer Controller
- Amazon EKS
- Amazon RDS for PostgreSQL
- ExternalDNS
- Ingress 
- Route 53

### CI/CD

- Self-managed GitLab
- GitLab Runner
- GitLab Container Registry
- GitLab CI/CD Pipeline
- Docker
- Kubernetes Deploy

### Monitoring

- Prometheus
- Grafana
- Metrics Server
- Spring Boot Actuator
- Kubernetes HPA

---

## 팀 역할

| 담당 | 주요 역할 |
| --- | --- |
| Backend | Spring Boot API, 인증/인가, Project/Task 도메인, DB 연동, Actuator |
| Frontend | React UI, API 연동, 인증 처리, 프로젝트/업무 관리 화면 |
| Infra / Kubernetes | AWS, Terraform, VPC, EKS, RDS, Ingress 및 Kubernetes 리소스 |
| CI/CD / Monitoring | GitLab, Runner, Pipeline, Registry, 자동 배포, Prometheus/Grafana |

> 역할은 주요 담당 영역을 기준으로 구분하며, 실제 통합 과정에서는 영역 간 협업을 통해 진행합니다.

---

## 문서 목차

- [[기능 요구사항]]
- [[비기능 요구사항]]
- [[API 명세서]]
- [[ERD]]
- [[기술 스택]]
- [[프로젝트 구조]]
- [[시스템 아키텍처]]
- [[AWS 인프라 아키텍처]]
- [[Kubernetes 구성]]
- [[CI CD 파이프라인]]
- [[모니터링 구성]]
- [[인프라 배포 가이드]]
- [[Git 브랜치 전략]]
- [[Frontend 구현 문서]]
- [[기능별 구현 문서]]
- [[트러블슈팅]]


---

## 문서 관리 기준

GitHub Wiki는 프로젝트의 **현재 구조와 구현 상태를 설명하는 기술 문서**를 중심으로 관리합니다.

기능 또는 인프라 구조가 변경될 경우 관련 Wiki 문서도 함께 수정하여 실제 프로젝트 상태와 문서의 차이가 발생하지 않도록 관리합니다.

주요 설계 결정 및 트러블슈팅 내용은 각 기능별 구현 문서 또는 트러블슈팅 문서에 기록합니다.

---

## 참고

- **소스 코드 관리:** GitHub Repository
- **이슈 / PR 트래킹:** GitHub Issues / Pull Requests
- **CI/CD:** Self-managed GitLab / GitLab Runner
- **인프라:** AWS / Terraform / Kubernetes
- **모니터링:** Prometheus / Grafana
- **회의 및 진행 기록:** 별도 협업 문서에서 관리