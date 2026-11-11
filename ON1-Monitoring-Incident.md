# ON1 — 모니터링·장애 대응

[ON1 문서 홈](ON1%E2%80%90Onprem%E2%80%90Design)

## 1. 관측 구성

Prometheus Helm chart `29.37.0`, release `onprem-monitoring`, namespace `monitoring`을 사용했다. base values에 실제 알림 규칙·Alertmanager 설정을 중첩 적용한다. base의 `alertmanager.enabled=false`만 보고 최종 Alertmanager가 없다고 판단하지 않는다.

| 수집 job / 구성 | 대상·범위 |
|---|---|
| backend | `/actuator/prometheus`, namespace·pod·node 라벨 |
| kube-state-metrics | Deployment·Pod·Node·HPA·CronJob 상태. 수집 가능한 리소스와 실제 존재는 구분 |
| node-exporter | 노드 CPU·메모리, node 라벨 사용 |
| prometheus | 자체 수집 |
| Prometheus 저장 | worker-02 local PV 3Gi, 설정 retention 2d / retentionSize 2GB |
| Alertmanager | worker-02 단일 인스턴스, persistence=false |

기본 scrape 60초, Backend 가용성 규칙 평가 30초다. Prometheus 크기 보관 설정은 WAL 등 전체 파일시스템 쿼터가 아니다. 온프레미스 HPA, PostgreSQL exporter, Traefik 전용 지표, 로그 수집·Grafana는 이 최소 구성의 완료 항목에 넣지 않는다.

## 2. 알림 전송과 지표 조회를 구분

```mermaid
flowchart TD
  KSM["kube-state-metrics"] --> Prom["Prometheus · 규칙 평가"]
  Prom --> AM["Alertmanager · 라우팅"]
  AM -->|"발생·종료 웹훅 / HTTPS"| AWS["AWS DevFlow · 장애 화면"]
  AWS -.->|"지표 조회 · 최종 검증 대기"| Egress["EKS Egress / Tailscale"]
  Egress -.-> Prom
```

확인한 알림은 `DevFlowBackendUnavailable`: namespace=devflow, deployment=backend의 **목표 replicas > 0이면서 Available < 1이 2분 지속**될 때 firing한다. `devflow_env=dev`, service=backend, severity=warning이다. replicas를 0으로 바꾸면 이 규칙 조건을 충족하지 않을 수 있다.

Alertmanager는 `group_wait=10s`, `group_interval=30s`, `repeat_interval=4h`, `send_resolved=true`로 AWS `/api/webhooks/alertmanager`에 전송한다. Secret `monitoring/devflow-aws-alertmanager-webhook`의 `alertmanager-token`을 파일로 읽는다. 알림의 종료 통지와 DevFlow에서 사람이 수행하는 해결 처리는 구분한다.

Tailscale 접근 정책 테스트에는 EKS Egress → 온프레미스 Prometheus TCP 9090 허용 및 다른 포트 거부가 있다. 이는 정책 검증이며 실제 EKS Backend 연결 성공 증거가 아니다. 온프레미스·EKS OAuth client를 분리했고 EKS용 발급 정보를 AWS 담당자에게 전달했다. EKS 설치·DNS·API 검증은 후속 확인 대상이다.

## 3. 실제 장애 검증: 2026-11-06

온프레미스 Backend readiness 경로를 일시 변경해 가용성 실패를 주입했다. 시작 전 8분 뒤 원래 설정을 복구하는 자동 작업을 예약했고 알림 확인 후 직접 복구했다. 전체 VM이나 DB를 중단한 시험은 아니다.

| 단계 | KST / 판정 |
|---|---|
| 장애 주입 시작 기록 | 11:46:38 |
| AWS 화면의 발생 표시 | 11:48, 분 단위 표시 |
| AWS 알림을 확인한 뒤 남긴 기록 | 11:51:03 |
| Backend 복구 확인 | 11:52:17 |
| 주입 기록 → Backend 복구 확인 | **5분 39초** |

확인 결과:

- AWS DevFlow 화면을 유지하며 `Backend 사용 가능 Pod 없음`·사이드바 배지 확인.
- 확인·담당자 지정 후 복구 진행. 온프레미스 Backend Available 1/1, readiness UP·HTTP 200.
- Argo CD Synced / Healthy, 종료 알림 반영 후 `현재 안정화됨` 표시.
- 수동 해결 후 열린 장애 0·최근 해결 2. 전체 장애·모니터링·사이드바 건수 일치 및 대시보드 배너 해제 확인.

4분 25초는 알림을 화면에서 확인한 뒤 기록하기까지의 구간이 포함돼 정확한 전송 지연이 아니다. 5분 39초도 사람이 해결 버튼을 누를 때까지의 시간이 아니다. 기존 #82의 “주입 후 1분 이내”는 `for:2m` 규칙과 맞지 않아 미충족으로 남긴다. 발생 당시 대시보드 배너 증빙과 화면의 명시적 dev 환경 표시는 미확인이다.

11/5 `DevFlowAwsWebhookTest`는 Alertmanager API에 직접 넣은 전송 시험이다. 11/6 실제 Prometheus 감지 시험과 구분한다.

## 4. 장애 대응표

| 증상 | 확인 순서 | 대응·복구 판정 |
|---|---|---|
| Backend 가용성 0 | events → Pod 상태·로그 → startup/readiness → DB·Redis·Secret·이미지 | 변경 원인 복구, rollout·Available 1/1·readiness 200·대표 API 확인 |
| 장애 시험 뒤 OutOfSync | 실제 Pod template와 Git의 readiness 비교 | 원래 경로 `/actuator/health/readiness` 복구, 예약 복구 작업 상태 확인, Git·실행 상태 일치 |
| PostSync 실패 | 온프레미스 readiness → AWS 접속 → 토큰·프로젝트·응답 | 앱 장애와 기록 전송 실패를 분리. 재실행 전 AWS 이력 확인 |
| AWS 알림 미표시 | 규칙 pending/firing → Alertmanager → 웹훅 로그·수신 HTTP → 프로젝트 | 알림 상태·route·Secret 파일 마운트·전송 대상 확인. 원인 기록 후 재시험 |
| dev 환경 DNS 실패 | EKS Service 존재 → Backend 내부 DNS → TCP 9090 → Prometheus API → 앱 검증 정책 | AWS 담당자가 EKS에서 확인. 온프레미스 주소를 임의의 다른 namespace로 바꾸지 않음 |
| Redis 중단 | Pod·Service·인증, Backend timeout·WARN, 외부 API | 복구 후 PONG·조회 확인. 10/20 모니터링 조회는 유지됐으나 summary 10.30초 지연 관찰 |
| GitHub 조회 502/403 | 응답 메시지·API limit·GitHub 토큰 권한 | Redis 문제로 단정하지 않음. 토큰 등록·갱신 후 파이프라인 재조회 |
| PVC Pending·DB 기동 실패 | Bound·nodeAffinity·디렉터리·권한·디스크·노드 Ready | 노드·볼륨 복구. PV/PVC 삭제로 해결하려 하지 않음 |
| 백업 실패 | 예약 시각·VM·Job 로그·저장소·원본 접근 | 원인 수정 후 중복 실행을 피하고 수동 백업·복원 점검 |

## 5. 읽기 전용 복구 확인: CP

```bash
kubectl get nodes
kubectl get pods -n devflow -o wide
kubectl get events -n devflow --sort-by=.lastTimestamp
kubectl get deployment backend -n devflow
kubectl get deployment backend -n devflow \
  -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" readiness: "}{.readinessProbe.httpGet.path}{"\n"}{end}'
kubectl get application devflow-onprem -n argocd \
  -o jsonpath='{.status.sync.status}{" / "}{.status.health.status}{"\n"}'
kubectl get pods -n monitoring
```

복구 완료는 클러스터 상태, readiness, 사용자 기능, 알림 종료, 화면 해결과 건수까지 확인해 판단한다. 상태가 복구됐다고 장애 이력을 삭제하지 않는다.

## 6. 재시험 조건

발표 중 새 장애를 즉석 주입하지 않는다. 재시험이 필요하면 적용 전 변경 범위·원본 설정·유효한 자동 복구 수단과 실행 창을 확보한다. 원하는 replicas를 0으로 만드는 시험은 이 규칙과 맞지 않는다. CP·VM 중지는 알림 경로까지 중단할 수 있어 별도 시나리오다. 종료 후 예약 작업이 원치 않게 다시 동작하지 않도록 실행·예약 상태를 확인한다.

## 출처

- [수집 설정](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/monitoring/values.yaml) · [가용성 규칙](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/monitoring/backend-alert-values.yaml)
- [AWS 알림 설정](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/monitoring/alertmanager-aws-values.yaml) · [운영 메모](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/monitoring/AWS-WEBHOOK.md)
- [#82 실제 장애 결과와 시간 판정](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6676589064)
