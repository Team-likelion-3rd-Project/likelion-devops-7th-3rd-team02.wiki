# ON1 — 온프레미스 설계·운영 최종 문서

| 항목 | 기준 |
|---|---|
| 프로젝트·담당 | DevFlow 3차 / 최윤재(ON1) |
| 문서 갱신 | 2026-11-11, 한국 시간 |
| 구성 근거 | 저장소 develop의 `3ed8e37` 및 실제 실행·검증 기록 |
| 마지막 통합 검증 | 2026-11-06: PostSync, 실제 Backend 장애, DB·첨부 복원 |
| 현재 상태의 의미 | 검증 당시의 결과를 기록한다. 11월 11일 실시간 클러스터 점검을 뜻하지 않는다. |

## 1. 목적과 문서 탐색

개인 Windows PC의 VirtualBox VM 3대에 kubeadm 클러스터를 구축하고 DevFlow·PostgreSQL·Redis를 실행했다. 온프레미스 앱의 배포 이력과 장애 알림은 AWS DevFlow에 전송하며, 데이터는 운영 경로와 분리해 복원·비교했다.

| 문서 | 포함 내용 |
|---|---|
| [VM·네트워크 설계](ON1-VM-Network) | 실제 VM 사양 이력, 선택 이유, CIDR·Ingress·접근 경로 |
| [GitOps 배포·롤백](ON1-GitOps-Deployment-Rollback) | 소유권, 고정 SHA, digest, 수동 전체 Sync, PostSync, 복구 기준 |
| [백업·복원](ON1-Backup-Restore) | 일정·보관·위치, 수동 백업, 격리 복원, 검증·RPO/RTO 한계 |
| [모니터링·장애 대응](ON1-Monitoring-Incident) | 수집·알림 구조, 실제 장애 결과, 운영 대응표 |
| [운영 인수인계·제한 사항](ON1-Operations-Handover) | 시작·종료·일상 점검, Secret, 미완료·후속 작업 |
| [검증 결과·출처](ON1-Validation-Evidence) | 날짜별 증거, PR·이슈, 완료와 미검증 구분 |

## 2. 실제 구성도

```mermaid
flowchart TD
  subgraph PC["개인 PC · VirtualBox · 단일 물리 호스트"]
    CP["CP 01 · API / etcd"]
    W1["Worker 01 · Backend / PostgreSQL / 첨부파일"]
    W2["Worker 02 · Frontend / Redis / Prometheus / Alertmanager"]
    CP -->|"클러스터 제어"| W1
    CP -->|"클러스터 제어"| W2
    W1 <-->|"Calico Pod 통신"| W2
  end
  Admin["관리자 PC · 브라우저 / SSH"] -->|"Host-only / NodePort"| W2
```

이 그림은 앱·데이터·주요 관측 구성의 고정 배치를 요약한다. Argo CD·Traefik 등 추가 플랫폼 Pod의 실제 노드는 `kubectl get pods -A -o wide`로 확인한다. Worker 02로 들어온 Ingress 요청은 Service를 통해 Worker 01 Backend에도 전달된다.

```mermaid
flowchart TD
  Git["앱 저장소 · onprem overlay"] -->|"선택한 SHA 읽기"| Argo["온프레미스 Argo CD"]
  Argo -->|"운영자 수동 전체 Sync"| Apps["Frontend / Backend"]
  Apps -->|"정상화 후 훅"| Hook["PostSync Job"]
  Hook -->|"HTTPS · 배포 기록"| AWS["AWS DevFlow"]
  Prom["온프레미스 Prometheus"] --> AM["Alertmanager"]
  AM -->|"HTTPS · 발생 / 종료 알림"| AWS
```

위 웹훅 두 경로는 실제 AWS 수신을 검증했다. AWS Backend가 온프레미스 Prometheus를 조회하는 경로는 별개다. Tailscale 온프레미스 측 준비는 완료했지만, EKS Egress DNS와 최종 프로젝트 지표 조회의 성공 근거는 아직 확보하지 못했다.

## 3. 초기 설계에서 달라진 결정

| 초기 제안 | 최종 확인 구성·이유 |
|---|---|
| 큰 VM 3대 + 별도 Runner VM | 노트북 자원에 맞춘 VM 3대. 확인한 이미지 빌드는 GitHub-hosted runner에서 수행 |
| 앱 각 2 replicas·무중단 RollingUpdate | Frontend·Backend 각 1개. Backend는 `Recreate`, worker-01 로컬 첨부 PVC 사용. 배포 중 중단 가능 |
| `gitops/onprem` 브랜치 + Auto Sync/Self Heal | 앱 저장소의 `k8s/overlays/onprem`, 고정 커밋 SHA + 수동 전체 Sync. 자동 동기화·자동 삭제 미설정 |
| 온프레미스·AWS 공통 Helm 전환 | 온프레미스 앱은 Kustomize 유지. 플랫폼은 Helm. AWS 앱 배포와 경로를 구분 |
| etcd·PKI·외부 백업까지 포괄 | 검증 완료 범위는 PostgreSQL public 스키마와 로컬 첨부. etcd·PKI 전체 재해복구와 외부 장비 보관은 미검증 |

self-hosted Runner, 공통 Helm 전환, Auto Sync를 설계 목표에 포함했던 것과 실제 완료는 다르다. 현재 배포 경로의 필수 구성으로 완료 처리하지 않는다.

## 4. 검증 요약

- kubeadm 노드 3대 Ready, Calico 노드 간 통신, Metrics Server 조회 확인.
- 온프레미스 테스트 프로젝트에서 앱·노드 지표 표시, Redis 중단 시 readiness·모니터링 조회 유지 확인. 조회 지연은 별도 기록.
- #90 전체 Sync 후 `Synced / Healthy / Succeeded`, PostSync 완료. 같은 릴리스 재동기화에서 이력 ID `3` 유지.
- 실제 Backend 준비 상태 실패 → AWS 장애·배지 → Backend 복구 → 안정화 표시 → 수동 해결. 최종 열린 장애 `0`.
- DB·파일 격리 복원: 프로젝트 `2`, 업무 `3`, 첨부 `1`의 행 데이터 일치, 파일 목록·SHA-256 일치, Flyway V1~V8 성공.

## 5. 운영 경계

단일 PC·단일 control-plane·노드 로컬 볼륨 구성이다. Pod 재생성 후 보존은 검증했지만 노트북·VDI 유실, 무중단 DB failover, AWS RDS·S3 복원까지 보장하는 결과는 아니다. 목표 복구 시간과 실제 측정값도 구분한다.
