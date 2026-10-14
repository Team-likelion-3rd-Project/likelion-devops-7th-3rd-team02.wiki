# ON1 — 온프레미스 설계

| 항목 | 내용 |
|---|---|
| 프로젝트 | DevFlow 3차 프로젝트 |
| 담당 | 최윤재 — ON 온프레미스 |
| 기준 | M1 ON1, M2 kubeadm VM 3대, M3 develop 자동 배포 |
| 작성일 | 2026-10-14 |
| 상태 | 설계 v1.0 / Wiki 등록 / 팀 검토·구축·성능·복구 검증 미완료 |
| 확정 범위 | kubeadm 멀티노드, 온프레미스 앱 배포, self-hosted runner, Argo CD, Redis |

## 1. 목적과 범위

개인 PC의 VM에 control-plane 1대와 worker 2대로 kubeadm 클러스터를 구성한다. 온프레미스에 Frontend, Backend, PostgreSQL, Redis를 배포하고, GitHub Actions의 CI와 Argo CD의 CD를 연결한다.

온프레미스는 develop 통합 테스트 환경이다. M4는 AWS Console로 EC2 kubeadm 운영 환경을 구성하고, M5는 Terraform 기반 EKS/ECS로 이전한다. 이 문서의 직접 대상은 온프레미스이며 AWS 상세 설계는 CL 담당 문서와 연결한다.

Argo CD·Redis는 프로젝트에 포함한다. 현재 develop의 docker-compose.yml은 PostgreSQL 17·Backend·Frontend이며 Redis는 아직 없다. Redis 기능·연결 코드·장애 처리 추가는 BE 담당과 합의한다.

개인 PC 안의 여러 VM은 독립 물리 서버가 아니다. 단일 control-plane·로컬 디스크·단일 PC 장애는 별도의 가용성 한계로 기록한다.

## 2. 설계 결정과 이유

| 항목 | 선택 | 이유·조건 |
|---|---|---|
| OS | Ubuntu Server 24.04 LTS | 실습 기준 OS 통일. 설치 전 PC 가상화 호환 확인 |
| Kubernetes | kubeadm, control-plane 1 + worker 2 | M2 멀티노드 요구 충족·클러스터 구성 학습 |
| 런타임 | containerd | Kubernetes CRI 런타임과 빌드 도구 역할 분리 |
| cgroup | kubelet·containerd 모두 systemd | 드라이버 불일치 방지 |
| CNI | Calico, VXLAN Always | 노드 간 overlay와 NetworkPolicy 제공, BGP 의존 줄임 |
| NIC | NAT + Host-only | outbound 인터넷과 PC·VM 간 고정 내부 통신 분리 |
| Ingress | Traefik Kubernetes Ingress provider | 일반 Ingress 리소스 사용, ALB 전용 설정 제거 |
| CI | GitHub Actions + GHCR | 실제 M3 요구 기준 |
| Runner | 별도 ci-runner VM 권장 | 클러스터 노드에 빌드·작업 실행 권한 혼합 방지 |
| CD | 온프레미스 클러스터 내부 Argo CD | CI에 Kubernetes 쓰기 자격증명 없이 GitOps 배포 |
| Registry | M3 GHCR, M5 ECR 경로는 CL 협의 | Milestone 단계와 일치 |
| DB | PostgreSQL 17, 단일 StatefulSet + local PV | 기존 앱과 일치, VM 재부팅·Pod 재생성 시 데이터 보존 |
| Redis | 우선 캐시, 단일 Deployment | 원본 데이터를 DB에 두고 캐시는 재생성 |
| 이미지 | SHA 태그 + 배포 시 digest | 추적·복구·재빌드 없는 동일 버전 확인 |
| 설정 관리 | Kustomize base + onprem overlay | M2·M3 시작 구성. M5 공통 Helm chart로 전환 |

정확한 Kubernetes·containerd·Calico·Traefik·Argo CD·Redis 버전은 M2 설치 직전에 공식 호환표로 검증하고 고정한다. latest 태그·미고정 설치 스크립트를 재현성 기준으로 사용하지 않는다.

ingress-nginx는 2026년 3월 이후 유지보수 종료가 공지되어 신규 선택에서 제외한다. 이는 Frontend의 정적 파일 Nginx 컨테이너 사용과 별개다.

## 3. VM 배치와 자원 예산

### VM 계획

아래 사양은 시작 예산이며 실제 PC 사양 확인 전 구축 확정값이 아니다.

| VM | 역할 | 제안 vCPU / RAM / 디스크 | Host-only IP 예시 |
|---|---|---|---|
| onprem-cp-01 | API server, scheduler, controller, 단일 etcd | 2 / 4GB / 40GB | 192.168.56.10 |
| onprem-worker-01 | 앱, PostgreSQL 데이터 노드, 일부 플랫폼 Pod | 4 / 6GB / 80GB | 192.168.56.11 |
| onprem-worker-02 | 앱, Redis, 일부 플랫폼 Pod | 4 / 6GB / 60GB | 192.168.56.12 |
| onprem-ci-01 | self-hosted Actions runner | 2 / 2GB / 30GB | 192.168.56.20 |
| 관리자 PC | SSH·브라우저·kubectl | VM 합계 18GB 외 호스트 여유 필요 | 192.168.56.1 |

클러스터는 정확히 3개 VM이며 Runner VM은 별도 1대다. 이미지 빌드·PR 테스트는 GitHub-hosted runner에서 실행하고 로컬 Runner는 신뢰된 배포 흐름의 Manifest 갱신·HTTP 검증을 담당해 자원·권한을 줄인다.

호스트 RAM 32GB급을 우선 예산으로 생각하되 실제 CPU·RAM·디스크를 확인한다. 16GB PC라면 이 표 그대로 실행하지 않는다. 축소 실측 또는 Runner 배치 변경·교육 환경 활용을 검토하되 VM 3대 kubeadm 요구는 유지한다.

### 배치 구성도

```mermaid
flowchart TD
  GitHub["GitHub — 코드 / GitOps 배포 설정"]
  GHCR["GHCR — 앱 이미지"]
  subgraph PC["개인 PC — 동일 물리 호스트"]
    Admin["관리자 브라우저 / SSH"]
    Runner["CI VM — self-hosted Runner"]
    subgraph K8S["kubeadm 클러스터 — 3개 VM"]
      CP["control-plane — API / 단일 etcd"]
      subgraph Workers["worker 01 / worker 02"]
        Argo["Argo CD"]
        Router["Traefik Ingress"]
        Apps["Frontend / Backend — 각 2 replicas 목표"]
        DB["PostgreSQL / local PV — worker 01"]
        Redis["Redis — 캐시"]
        Router -->|"Ingress 라우팅"| Apps
        Apps --> DB
        Apps --> Redis
      end
      Argo -->|"배포 적용"| CP
      CP -->|"스케줄링·제어"| Apps
    end
    Admin -->|"내부 NodePort"| Router
    Runner -->|"배포 버전·HTTP 확인"| Router
  end
  GitHub -->|"CI 작업"| Runner
  GitHub -->|"Git 설정 읽기"| Argo
  Runner -->|"배포 설정 갱신"| GitHub
  GHCR -->|"worker 런타임 이미지 Pull"| Apps
```

Argo CD는 배포하고 Traefik은 사용자 요청을 라우팅한다. 일반 workload는 worker에만 배치하고 control-plane taint를 유지한다.

Frontend·Backend replica는 topology spread로 두 worker에 분산한다. data workload는 단일 인스턴스이며 Redis·Argo CD·Ingress의 정확한 node 배치는 자원·스케줄링 결과에 따라 기록한다.

## 4. 네트워크 설계

| 구분 | 계획 |
|---|---|
| 노드망 | 192.168.56.0/24 — IP 충돌 확인 후 확정 |
| Pod CIDR | 10.244.0.0/16 — kubeadm·Calico IP pool 일치 |
| Service CIDR | 10.96.0.0/12 |
| NAT NIC | 인터넷·패키지·GitHub·GHCR outbound |
| Host-only NIC | 노드 간 통신·관리·Ingress 접근 |
| 테스트 호스트명 | devflow.onprem.test — PC hosts 파일에 worker IP 등록 |
| HTTP 주소 | http://devflow.onprem.test:30080 |
| HTTPS 주소 | https://devflow.onprem.test:30443 — 로컬 CA 신뢰 설정 후 |

위 CIDR는 설계 예시다. WSL·Docker·VPN·AWS VPC·기존 VM망과 중복 검사 후 채택한다.

노드 InternalIP, kubeadm advertise address, kubelet node-ip, Calico IP autodetection을 Host-only NIC 기준으로 맞춘다. default route는 NAT NIC를 사용한다. VM 복제 시 MAC·machine-id·hostname 중복을 제거한다.

### 접근 포트

| 출발지 | 목적지 | 포트 | 범위 |
|---|---|---|---|
| 관리자 PC | VM | TCP 22 | Host-only 관리 접근만 |
| 관리자·클러스터 노드 | control-plane | TCP 6443 | Kubernetes API |
| control-plane | etcd | TCP 2379/2380 | control-plane 내부 전용, worker·Runner 공개 금지 |
| control-plane·metrics-server·허용 플랫폼 Pod | 노드 kubelet | TCP 10250 | 필요한 출발지만 |
| 노드 | 노드 | UDP 4789 | Calico VXLAN |
| 관리자 PC·Runner | worker | TCP 30080/30443 | 선택한 Traefik NodePort만 |
| Pod | CoreDNS | UDP/TCP 53 | Service discovery |
| Backend | PostgreSQL Service | TCP 5432 | ClusterIP, 외부 미공개 |
| Backend | Redis Service | TCP 6379 | ClusterIP, 외부 미공개 |
| Runner·Argo CD | GitHub | HTTPS 443 | 작업·Manifest 조회/갱신 |
| worker | GHCR·다운로드 대상 | HTTPS 443 | 이미지 Pull |

controller/scheduler localhost 포트 등은 선택한 kubeadm 버전의 공식 목록으로 확인하고 불필요한 노드 외부 개방을 하지 않는다. NodePort 전체 30000~32767을 인터넷에 공개하지 않는다.

### 요청 흐름

브라우저 → Traefik NodePort → Ingress:

- / → frontend-service:80
- /api → backend-service:8080
- /actuator/prometheus → 외부 라우팅 없음, 내부 수집만
- DB·Redis → Backend가 내부 Service DNS로 접속

기존 k8s/ingress/ingress.yaml은 ALB 전용이므로 온프레미스 overlay에서 ingressClassName과 annotation·host를 교체한다. 브라우저 API 기준 주소는 /api로 유지한다.

NetworkPolicy는 devflow namespace default deny에서 시작해 Ingress→앱, Backend→DB/Redis, DNS, 모니터링 등 필요한 흐름을 허용한다. 정책 적용 전후 로그인·Pod 간 통신·메트릭 수집을 시험한다.

## 5. 저장소·배포 흐름

### Git 구조

| 구분 | 기준 |
|---|---|
| 코드·설계 | 기존 저장소 develop, feature/docs 브랜치→PR→리뷰 |
| 온프레미스 배포 상태 | gitops/onprem 전용 브랜치 — 신규 생성 예정 |
| Argo CD 조회 경로 | gitops/onprem의 k8s/overlays/onprem |
| Bootstrap | 관리자 설치: CNI·metrics-server·Traefik·Argo CD·namespace·Secret |
| AWS 배포 | main 기준, M4에서 CL과 최종 GitOps 경로 확정 |

CI가 protected develop에 직접 commit하지 않는다. 배포 전용 브랜치에는 CI가 검증된 앱 이미지 digest와 필요한 비민감 배포 설정만 반영한다. 저장소 정책에서 이 브랜치의 쓰기 주체를 제한한다.

현재 GitOps branch·overlay·Argo CD Application은 미구현이다. 기존 CI는 GitHub-hosted runner에서 빌드·테스트하며, 현재 조회한 ci.yml에는 이미지 배포 Job이 없다.

```mermaid
flowchart TD
  PR["PR 리뷰 후 develop 병합"] --> Tests["GitHub-hosted CI — 테스트 / 빌드"]
  Tests -->|"통과"| Push["GHCR Push — SHA / digest"]
  Tests -->|"실패"| Stop["배포 중단 / 실패 기록"]
  Push --> Runner["self-hosted Runner — 검증된 Manifest 갱신"]
  Runner --> Git["gitops/onprem 변경"]
  Git --> Argo["Argo CD Auto Sync"]
  Argo --> Check["새 digest·readiness·로그인·대표 API 검증"]
  Check -->|"실패 또는 시간 초과"| Rollback["이전 digest로 Git 복구"]
  Check -->|"성공"| Record["배포 SHA·digest·결과 기록"]
  Rollback --> Argo
```

Milestone의 develop 자동 배포는 Argo CD를 통해 충족한다. CI Runner가 직접 kubectl apply를 실행하는 방식은 정상 배포 경로에 포함하지 않는다.

### 권한·보안

- PR·fork 코드는 GitHub-hosted runner에서만 시험한다. public 저장소의 외부 PR을 self-hosted runner에서 실행하지 않는다.
- self-hosted Job은 보호된 develop 병합 뒤 실행하며 임의 PR 코드 checkout·스크립트 실행을 하지 않는다.
- GITHUB_TOKEN은 Job별 최소 권한. GHCR Push와 배포 브랜치 쓰기 권한은 해당 Job에만 부여한다.
- Argo CD 저장소 인증은 Read-only. AppProject는 해당 저장소·devflow namespace·허용 리소스에 제한한다.
- Runner는 K8s 관리자 kubeconfig·etcd·DB 관리자 credential을 갖지 않는다.
- Registry Pull 인증은 프로젝트 한정 읽기 권한. 공개 이미지 여부와 private GHCR 인증·만료·교체 방식을 M3에서 기록한다.
- 실제 Secret 값은 관리자 bootstrap으로 생성하고 Argo CD 일반 앱 Sync에서 제외한다. 평문 Secret·.env·백업을 Git에 넣지 않는다.
- Argo CD UI는 관리자 port-forward로 접근하고 인터넷에 공개하지 않는다.

### 배포 정책

- Frontend·Backend 각 2 replicas 목표, RollingUpdate maxUnavailable=0·maxSurge=1
- readiness/startup/liveness와 graceful shutdown 사용, CPU·메모리 request 지정
- rollout 중 surge Pod를 위한 worker 자원 여유 확보
- rollout·새 release 확인의 초기 제한 시간 5분
- 동시에 같은 환경을 배포하지 않도록 Pipeline concurrency 설정, 진행 중 Job 강제 취소 금지
- 새 release SHA·digest 확인 없이 HTTP 200만으로 배포 성공 처리하지 않음
- Auto Sync + Self Heal 적용, 초기 Prune=false. DB·PVC 자동 삭제는 허용하지 않음
- HPA 도입 시 /spec/replicas diff 제외와 RespectIgnoreDifferences=true를 함께 구성
- M5 Helm 전환 시 GitOps 소유권과 기존 리소스 이름·State를 검토해 중복 관리 방지

## 6. Redis·DB·스토리지 정책

| 구성 | 역할 | 장애·보존 정책 |
|---|---|---|
| PostgreSQL | 업무·사용자 등 원본 데이터 | local PV + Retain + 정기 dump |
| Redis | 초기 설계는 조회 캐시 | TTL·용량 제한, 원본은 DB, 캐시 재생성 |
| Redis 사용 확장 | 세션·큐·락 등 | 사용 확정 전에 내구성·장애·백업 정책 다시 검토 |
| 앱 | 무상태 서비스 | worker 분산, Pod 재생성 |

Redis는 default no-persistence 캐시로 설계한다. Redis 장애 시 DB fallback·짧은 timeout·재시도 상한을 BE와 구현한다. 무제한 재시도와 DB 부하 폭증은 피하고 캐시 사용·미사용 결과를 측정한다.

Redis는 ACL 또는 비밀번호 인증을 적용하고 실제 값을 Secret에서 전달한다. maxmemory와 캐시 eviction 정책·TTL을 명시해 VM 메모리를 무제한 사용하지 않도록 한다.

세션·작업 큐·락처럼 캐시 손실로 끝나지 않는 용도에는 이 정책을 그대로 적용하지 않는다. RDB/AOF·복구·failover 요구를 따로 합의한다. Redis 배포는 ON, 실제 캐시 연동·장애 처리·검증 endpoint는 BE 역할이다.

PostgreSQL local PV는 worker-01 nodeAffinity, StorageClass WaitForFirstConsumer, reclaimPolicy Retain을 사용한다. worker-01 장애 시 DB는 다른 노드로 자동 이동하지 않으며 원래 노드 복구 또는 새 PV에 dump 복원이 필요하다.

공유 스토리지 없이 worker 장애의 무중단 DB failover를 주장하지 않는다. worker-02 장애와 DB 노드 장애를 각각 별도 시나리오로 시험한다.

## 7. 백업 대상·보관·복구

### 정책

| 대상 | 주기 | 보관 | 저장 위치·주의 |
|---|---|---|---|
| PostgreSQL | 매일 + 스키마 변경 전 | 일별 7개, 변경 전 최근 3개 | pg_dump custom 형식, VM 외 호스트 저장소 |
| etcd | 매일 + 클러스터 중요 변경 전 | 최근 7개 + 변경 전 최근 3개 | snapshot 검증, Secret 포함 가능하므로 암호화 |
| Kubernetes PKI·kubeadm 설정·encryption config/키(사용 시) | 최초 + 변경 시 | 현재·직전 복구 세트 | root 전용·암호화, snapshot과 함께 복구 가능해야 함 |
| Manifest·Argo CD Application·차트 | 변경 시 | Git 이력 | Secret 값 제외 |
| Secret 원본·인증 복구 자료 | 변경 시 | 현재·직전 암호화 세트 | 접근 제한, 토큰은 가능하면 재발급 |
| Redis 캐시 | 데이터 백업 안 함 | 해당 없음 | 설정은 Git 보관, DB에서 재생성 |
| M5 오프사이트 | 매일 백업 전송 | lifecycle 정책 별도 합의 | S3 암호화·Public 차단·최소 권한 |

호스트 복사본은 VM 손실에는 대비하지만 PC 디스크 전체 손실에는 충분하지 않다. M5 전에는 외장 저장소 등 호스트 밖 암호화 사본을 두는 것을 목표로 하고, 실제 확보 여부를 기록한다.

초기 제안 RPO는 DB·etcd 최대 24시간, 실습 RTO는 앱 롤백 10분·DB 복원 30분·control-plane 복원 60분이다. 측정 완료값·보장 SLA가 아니며 팀 검토와 M6 결과로 갱신한다.

백업 Job 실패·최근 성공 시각·파일 크기·checksum·복원 가능 여부를 확인한다. VM snapshot이나 실행 중 DB 데이터 디렉터리 단순 복사로 일관된 DB 백업을 대체하지 않는다.

### 복구 순서

1. 장애 범위 확인, 필요 시 Argo CD 자동 Sync 일시 정지
2. 복구 세트·버전·키 접근 확인
3. 새 격리 VM에서 control-plane/etcd 복구 리허설, snapshot integrity 확인
4. 런타임·네트워크·CNI·노드 Ready 복구
5. DB local PV·PostgreSQL 버전 확인, 격리 DB에 dump 복원·정합성 확인
6. Secret·Redis·앱·Ingress 복구
7. Git release·API·데이터 검증 후 자동 Sync 재개
8. 실제 RPO/RTO·유실 데이터·명령·로그를 Wiki 기록

etcd snapshot은 PostgreSQL PV 데이터 파일을 포함하지 않는다. 인증 자료 없이 snapshot만 저장하면 완전한 복구를 보장하지 못한다.

## 8. 온프레미스 롤백 정책

### 실행 조건

- 새 버전이 5분 내 Ready가 되지 않음
- 새 release 버전 불일치, 로그인·대표 API 필수 smoke test 실패
- 배포 후 관찰 구간의 오류율·p95가 합의한 기준 초과

성능 기준은 M1 성능 문서에서 baseline과 함께 확정한다. DB 장애·Registry 인증 실패 등 이미지 복구로 해결되지 않는 원인은 분리해 대응한다.

### 방법

1. 동일 환경의 다음 배포를 차단하고 실패 SHA·digest·로그 기록
2. gitops/onprem의 release Manifest를 직전 정상 digest로 되돌리는 commit 생성
3. Argo CD Sync·Healthy, 실제 release와 API·DB 상태 확인
4. 복구 결과 기록 후 배포 재개

Auto Sync 환경에서 kubectl rollout undo를 표준 복구로 사용하지 않는다. 긴급 수동 조작이 필요하면 자동 Sync를 먼저 정지하고 사후 Git 상태를 일치시킨다.

DB schema는 이전·새 앱 모두 읽을 수 있는 하위 호환 migration을 사용한다. 이미지 rollback과 DB rollback은 구분하고 destructive migration은 사전 백업·복원 계획 없이는 배포하지 않는다.

## 9. ON1 산출물과 M2 인수인계

### ON1 설계 체크리스트

- [x] VM 구성·역할·자원 예산
- [x] 노드/Pod/Service 네트워크·접근 경로
- [x] containerd·Calico·Traefik 선택과 이유
- [x] Argo CD 포함 배포·롤백 정책
- [x] Redis·PostgreSQL·local PV 역할·한계
- [x] 백업 대상·보관·복구·RPO/RTO 목표
- [ ] PC 사양·가상화 도구·CIDR 충돌 확인
- [ ] BE와 Redis 캐시 용도·fallback 확정
- [x] Wiki 설계 게시
- [ ] 팀 검토 완료

위 체크는 문서 작성 범위이며 실제 설치 완료가 아니다. Wiki 설계 등록은 완료했으며, PC 사양·Redis 용도 확인과 팀 검토는 후속 항목으로 관리한다.

### M2 완료 증거

노드 3대 Ready, Pod/Service 상태, DNS·Ingress·로그인·DB·Redis 연결, probe, Pod 재생성, PV 데이터 보존을 기록한다. CI 자동 배포·Argo CD 자동화는 M3, 정기 백업·모니터링은 M4, S3 전송·Helm은 M5, 측정된 복구 결과는 M6에서 완료한다.

### 공동 검토

| 확인 | 담당·이유 |
|---|---|
| PC 사양·가상화 제품 | ON — 위 자원·NIC 예산 적용 가능성 |
| Redis 용도·TTL·timeout·fallback | BE + ON — 실제 앱 동작과 인프라 정책 일치 |
| Frontend /api·Ingress | FE + ON — 브라우저·서비스 통신 |
| 클러스터 구축·네트워크 | ON + CL — M2 일정·상호 검증 |
| backup·RPO/RTO | ON + CL + BE — 데이터 복구 요구 |
| 버전 호환·Runner trust | ON + CL — 설치·배포 보안 |

## 10. 출처

- [M1 Milestone](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/milestone/2)
- [M2 Milestone](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/milestone/3)
- [M3 Milestone](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/milestone/4)
- [현재 Compose — PostgreSQL 17](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/develop/docker-compose.yml)
- [현재 CI](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/develop/.github/workflows/ci.yml)
- [기존 ALB Ingress](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/develop/k8s/ingress/ingress.yaml)
- [Kubernetes container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes ports](https://kubernetes.io/docs/reference/networking/ports-and-protocols/)
- [Calico VXLAN](https://docs.tigera.io/calico/latest/networking/configuring/vxlan-ipip)
- [Calico requirements](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements)
- [Traefik Kubernetes Ingress](https://doc.traefik.io/traefik/providers/kubernetes-ingress/)
- [Ingress NGINX retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Argo CD automated sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Argo CD sync options](https://argo-cd.readthedocs.io/en/latest/user-guide/sync-options/)
- [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Kubernetes local volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [etcd backup and restore](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [GitHub self-hosted runner security](https://docs.github.com/en/actions/reference/security/secure-use)
