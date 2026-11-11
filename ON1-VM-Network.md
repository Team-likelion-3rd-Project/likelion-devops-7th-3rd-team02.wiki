# ON1 — VM·네트워크 설계와 선택 이유

[ON1 문서 홈](ON1%E2%80%90Onprem%E2%80%90Design)

## 1. 자원과 사양 이력

호스트는 Windows / Ryzen 5 6600U(6코어·12스레드) / 사용 가능 총 RAM 약 13.7GB / VirtualBox다. 아래는 2026-10-19 기록에서 확인한 할당값이다. 이후 CP 메모리 증설 언급이 있어, 최종 현재 RAM을 이 표로 단정하지 않는다. 인수인계 때 VirtualBox 설정으로 갱신한다.

| VM | 역할 | vCPU | RAM: 10/19 기록 | VDI | Host-only IP |
|---|---|---:|---:|---:|---|
| onprem-cp-01 | API server·scheduler·controller·etcd | 2 | 2048MB, 이후 증설값 재확인 | 20GB 동적 | 192.168.56.10 |
| onprem-worker-01 | Backend·PostgreSQL·첨부·kube-state-metrics·Tailscale Operator | 2 | 2560MB | 20GB 동적 | 192.168.56.11 |
| onprem-worker-02 | Frontend·Redis·Prometheus·Alertmanager·DB 백업 | 2 | 2560MB | 20GB 동적 | 192.168.56.12 |

처음 설치 시 세 VM은 각각 RAM 2048MB로 시작했다. 초기 ON1 문서의 4GB/6GB/6GB와 별도 Runner 2GB 표는 제안 예산이었으며 실제 구축값이 아니다. 동적 VDI도 최대 크기와 호스트 여유 공간의 제약을 받는다.

## 2. 선택 이유와 대가

| 선택 | 이유 | 대가·주의 |
|---|---|---|
| kubeadm, CP 1 + Worker 2 | 클러스터 구성과 노드 간 통신을 직접 검증 | CP 장애 시 제어 기능 중단, HA 아님 |
| Ubuntu Server 24.04.5 LTS | VM 운영·설치 기준 통일 | OS·커널 업데이트 후 재점검 필요 |
| containerd 2.2.1 / systemd cgroup | CRI 런타임 구성과 kubelet cgroup 일치 | 빌드 도구·Registry와 역할 분리 |
| Kubernetes 1.36.5 | 구축 시 고정한 kubeadm·kubelet·kubectl 버전 통일 | 장기 지원·보안 업데이트 정책은 별도 |
| Calico 3.33.0 / VXLAN / BGP 비활성 | NAT·Host-only 환경의 노드 간 Pod 통신 | CNI 설치만으로 정책 기반 차단을 입증하지 않음 |
| NAT + Host-only | 인터넷 outbound와 고정 관리·노드망 분리 | 다른 PC에서 Host-only로 직접 들어올 수 없음 |
| Traefik NodePort | 온프레미스에서 ALB 없이 Ingress 제공 | 외부 인터넷 서비스나 HTTPS 완료와 구분 |
| 로컬 PV + Retain | 작은 환경에서 Pod 교체 후 데이터 보존 | 노드·디스크에 종속, Retain은 백업 아님 |
| 앱 각 1개, 빌드는 호스팅 runner | 호스트 메모리 예산 절약 | HA·무중단 배포 아님 |

Metrics Server 설치 시 kubelet IP SAN 부재로 TLS 오류가 있었다. kubelet serving CSR 발급·승인 후 APIService 정상과 `kubectl top`을 확인했다. CSR은 요청 노드와 IP를 검토하고 승인한다. 무차별 CSR 승인이나 TLS 검증 우회를 표준 절차로 삼지 않는다.

## 3. 네트워크와 접속

| 구분 | 실제 기준 |
|---|---|
| Adapter 1 / enp0s3 | NAT, 패키지·GitHub·GHCR 등 outbound |
| Adapter 2 / enp0s8 | Host-only, 고정 노드 IP·SSH·관리·노드 간 통신 |
| 노드망 | 192.168.56.0/24 |
| Pod CIDR | 10.244.0.0/16 |
| Service CIDR | 10.96.0.0/12 |
| Windows hosts | `192.168.56.12 devflow.onprem.test` |
| 앱 접속 | `http://devflow.onprem.test:30080` |
| Ingress | `devflow` / ingressClass `traefik` / `/api` → backend:8080, `/` → frontend:80 |
| Traefik 포트 | NodePort 30080, 30443. TLS 인증서·HTTPS 완료는 별도 검증 |

NodePort 진입 노드와 Traefik Pod 배치 노드는 다를 수 있다. kubelet node-ip, kubeadm API 주소, Calico 주소 감지는 Host-only 기준으로 맞췄다. Host-only NIC에 기본 게이트웨이를 추가하지 않고 NAT의 default route를 유지했다. VM 복제 후 hostname·MAC·UUID·machine-id·SSH host key 중복을 확인했다.

```mermaid
flowchart TD
  Browser["Windows 브라우저"] -->|"devflow.onprem.test:30080"| NP["Worker NodePort"]
  NP --> Traefik["Traefik · Ingress"]
  Traefik -->|"/"| FE["Frontend Service :80"]
  Traefik -->|"/api"| BE["Backend Service :8080"]
  BE --> PG["PostgreSQL :5432"]
  BE --> Redis["Redis :6379"]
```

온프레미스 Ingress의 확인된 규칙은 `/api`와 `/`다. AWS의 HTTPS·소셜 로그인 완료를 이 Ingress의 `/oauth2`·`/login/oauth2` 설정 완료로 옮겨 적지 않는다.

## 4. Argo CD 관리자 접속

CP SSH에서 아래 port-forward를 유지한다.

```bash
kubectl port-forward -n argocd svc/argocd-server --address 127.0.0.1 8443:443
```

Windows PowerShell의 별도 터미널에서 SSH 터널을 유지한 뒤 `https://localhost:8443`에 접속한다.

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8443:127.0.0.1:8443 devflow@192.168.56.10
```

Argo CD 관리 UI를 인터넷에 공개한 구성으로 설명하지 않는다. 터미널 종료로 터널이 끊긴 것과 클러스터 장애를 구분한다.

## 5. 세 가지 Prometheus 주소를 구분

| 주소·역할 | 유효 범위·판정 |
|---|---|
| `http://onprem-prometheus.monitoring.svc.cluster.local:9090` | 온프레미스 클러스터 내부의 실제 Prometheus Service |
| `devflow-onprem-prometheus.tailb52713.ts.net:9090` | 당시 전달한 Tailscale MagicDNS. 재생성 후 상태에서 재확인 |
| `http://onprem-prometheus.devflow.svc.cluster.local:9090` | EKS 측에 만들기로 한 Egress Service의 합의 주소. 생성·Backend DNS 성공 미확인 |

세 번째 이름은 첫 번째 Service의 namespace만 바꾼 실제 주소가 아니다. EKS에서 해당 Egress Service와 Tailscale 연결을 구성해야 한다. AWS 웹사이트가 열린다는 사실은 이 경로의 DNS·TCP·Prometheus API 성공을 증명하지 않는다.

온프레미스 값은 `namespace=devflow`, `appDeployment=backend`, `metricsJob=backend`, `nodeLabel=node`, AWS 사용 해제다. 이 값이 맞아도 AWS Backend의 네트워크 경로가 없으면 연결할 수 없다.

## 출처

- [10/19 구축 기록](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/docs/onprem/validation-20261019.md)
- [Traefik 설정](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/traefik/values.yaml)
- [Tailscale 연결 구성](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/tailscale/README.md)
