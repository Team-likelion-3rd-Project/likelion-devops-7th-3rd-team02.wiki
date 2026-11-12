# team-02 Wiki

**DevFlow** — 프로젝트·업무 관리와 빌드·배포·운영 상태를 하나의 흐름으로 연결하는 DevOps 통합 프로젝트 관리 시스템
프로젝트 소개는 [메인 README](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02)를 참고해주세요.

## 문서 목록

### Start Here
- **[기획 배경](기획-배경)** — 문제 정의, 목표, 범위
- **[User Flows](User-Flows)** — 사용자 시나리오 흐름
- **[UI Screens](UI-Screens)** — 주요 화면 스크린샷

### 아키텍처 & 설계
- **[ON1 온프레미스 설계](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/wiki/ON1%E2%80%90Onprem%E2%80%90Design)** — 최종 구성·VM/네트워크·GitOps 배포/롤백·백업/복원·장애 대응·검증 근거 (2026-11-11 갱신)
- **[System Architecture](System-Architecture)** — 전체 구조(온프레미스 → 클라우드 → IaC), 실측 검증 결과
- **[ERD](ERD)** — DB 스키마
- **[API Specification](API-Specification)** — 최종 엔드포인트·권한 목록, 오류 코드
- **[Backend API 구현 목록](Backend-API-구현-목록)** — 구현한 API 50개의 최종 현황, 요청·응답 형식, 클라우드 연결·첨부파일·파이프라인 단계 규칙

### 운영
- **[배포 가이드](배포-가이드)** — 배포 정책, 롤백 정책
- **[배포 절차](배포-절차)** — 배포 절차 AtoZ
- **[Backend 배포 설정](Backend-배포-설정)** — Backend 환경변수(Secret/ConfigMap), DB 계정·Flyway, Redis, 헬스체크, 배포 후 확인 목록
- **[장애 시나리오](장애-시나리오)** — 장애 유형별 대응, 백업/복구
- **[성능 테스트](성능-테스트)** — 퍼포먼스 테스트 시나리오와 개선 결과
- **[회의록](회의록)** — 회의록 이슈 모음
- **[트러블슈팅](트러블슈팅)** — 해결한 문제 기록

---

## 2차 프로젝트 문서

2차 프로젝트(AWS EKS + Self-managed GitLab) Wiki를 그대로 옮긴 문서입니다. 3차 문서를 작성할 때 참고 자료로 사용합니다.

원본: [2차 Wiki](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team02/wiki)

이관 과정(옮긴 것, 뺀 것, 후속 과제)은 [2차 → 3차 이관 기록](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/develop/docs/migration/2nd-to-3rd.md)에 정리되어 있습니다.

| 분류 | 문서 |
|------|------|
| 개요 | [2차 프로젝트 개요](2차-프로젝트-개요) (2차 Wiki의 Home) |
| 요구사항 | [기능 요구사항](기능-요구사항) · [비기능 요구사항](비기능-요구사항) |
| 애플리케이션 | [API 명세서](API-명세서) · [2차 ERD](2차-ERD) · [기술 스택](기술-스택) · [프로젝트 구조](프로젝트-구조) · [Frontend 구현 문서](Frontend-구현-문서) |
| 아키텍처 | [시스템 아키텍처](시스템-아키텍처) · [AWS 인프라 아키텍처](AWS-인프라-아키텍처) · [Kubernetes 구성](Kubernetes-구성) |
| DevOps | [CI/CD 파이프라인](CI-CD-파이프라인) · [모니터링 구성](모니터링-구성) · [인프라 배포 가이드](인프라-배포-가이드) |
| 개발 | [Git 브랜치 전략](Git-브랜치-전략) · [트러블슈팅](트러블슈팅) |
