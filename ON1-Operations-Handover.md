# ON1 — 운영 인수인계·제한 사항

[ON1 문서 홈](ON1%E2%80%90Onprem%E2%80%90Design)

## 1. 책임과 변경 경계

| 담당 | 범위 |
|---|---|
| 최윤재 / ON1 | 온프레미스 VM·클러스터·앱 overlay·플랫폼 설정·로컬 백업·장애 증거 |
| AWS 담당 | EKS 접근·Egress Service·AWS 네트워크·production 연결·IAM·RDS·S3·AWS 배포 |
| Backend 담당 | 설정 명세·앱 동작·마이그레이션 호환성·Webhook·복원 후 앱 확인 협업 |
| 프로젝트 OWNER | 팀원 초대·프로젝트별 환경과 토큰 등록. 클러스터 관리자와 별도 권한 |

AWS 콘솔 로그인 계정 보유와 EKS kubectl 권한은 다르다. MFA·CLI 세션·EKS 인증/권한이 준비돼야 EKS에서 진단할 수 있다. 개인 PC kubeconfig에 context가 없으면 그 터미널에서 바로 EKS를 조회할 수 없다.

## 2. 구성 인수인계 목록

| 위치 | 관리 대상 |
|---|---|
| 앱 저장소 `k8s/overlays/onprem` | 앱·Ingress·배포 기록 Job |
| `k8s/bootstrap/onprem/argocd`, `traefik` | 고정 차트 버전·설치 values·AppProject·초기 Application |
| `k8s/bootstrap/onprem/monitoring` | PV·Prometheus·알림 규칙·AWS Alertmanager 설정 |
| `k8s/bootstrap/onprem/backup`, `attachments` | 정기 백업·로컬 PV/PVC·복원 지침 |
| `k8s/bootstrap/onprem/tailscale` | 온프레미스 Operator·Prometheus 전용 Service |
| CP `$HOME/onprem-setup/validation` | 비공개 실행 로그·검증 파일·증거 |

플랫폼 Helm 변경 전 현재 전체 사용자 values를 권한 0700 디렉터리에 백업한다. 적용 시 차트 버전을 고정하고 기존 전체 설정에 변경 파일을 마지막으로 중첩해 렌더링·검토한다. base values만 단독 재적용해 기존 알림·수집을 지우지 않는다. `helm get values` 결과에 민감 정보가 있을 수 있으므로 Git에 올리지 않는다.

확인한 차트 버전: Traefik 41.7.1, Argo CD 10.10.5, Prometheus 29.37.0, Tailscale Operator 1.104.2. 새 설치 시점의 호환성·패키지 가용성은 다시 확인한다.

## 3. Secret·인증정보

| namespace / Secret | 사용처·키 이름 |
|---|---|
| devflow / ghcr-pull-secret | GHCR 이미지 읽기 인증 |
| devflow / backend-secret | DB·JWT·암호화·OAuth 등 앱 비밀 설정. 사용 키는 실제 앱 명세와 대조 |
| devflow / redis-secret | REDISCLI_AUTH → Backend REDIS_PASSWORD |
| devflow / devflow-project-webhooks | 기존 온프레미스 프로젝트 토큰, 이관 검증 중 보존 |
| devflow / devflow-aws-project-webhooks | AWS 프로젝트 deployment-token·alertmanager-token |
| monitoring / devflow-aws-alertmanager-webhook | Alertmanager가 파일로 읽는 alertmanager-token |
| tailscale / operator-oauth | 온프레미스 Operator client_id·client_secret |

문서에는 이름과 키만 적고 값·Secret YAML·토큰 화면은 넣지 않는다. AWS 프로젝트의 알림 토큰을 재발급하면 devflow와 monitoring의 별도 Secret을 함께 갱신한다. 배포 토큰도 해당 프로젝트와 일치하는지 확인한다. OAuth client는 온프레미스/EKS를 분리하고 환경별 최소 범위를 유지한다.

JWT_SECRET·DEVFLOW_ENCRYPTION_KEY는 기존 세션·암호화 데이터에 영향을 줄 수 있어 임의 교체하지 않는다. 교체가 필요하면 Backend 담당자와 데이터·세션 영향을 확인한다. 노출된 자격증명은 값 재전달보다 폐기·재발급 및 참조처 갱신으로 처리한다.

## 4. 시작·종료와 VM 중지

### 시작

1. 호스트 RAM·디스크와 VirtualBox 네트워크를 확인한다.
2. CP 시작, SSH와 Kubernetes API 응답을 확인한다.
3. Worker 01·02 시작 후 세 노드 Ready·CNI·CoreDNS를 확인한다.
4. PostgreSQL·Redis·PVC·Backend·Frontend·Traefik·모니터링·Tailscale을 확인한다.
5. HTTP·readiness·최근 백업 성공·Argo CD 상태와 앱 데이터를 확인한다.
6. AWS 지표 연동은 별도로 점검한다. SSH 창을 계속 열어두는 것 자체가 클러스터 실행 조건은 아니다.

### 정상 종료

백업·배포·장애 시험이 진행 중이지 않은지 확인하고 필요한 증거와 백업을 보호한다. 팀에 온프레미스 중단 시간을 공유한 뒤 Worker → CP 순서로 각 VM을 정상 종료하고 VirtualBox의 전원 꺼짐을 확인한다. 강제 전원 차단·실행 중 VDI 복사는 표준 백업이 아니다.

VM 일시정지·노트북 절전 동안 지표·알림·예약 백업은 지속 실행되지 않는다. 1시간 예약 지연 허용을 넘는 백업의 보충 실행을 가정하지 않는다. 복귀 후 노드·시간·네트워크·PVC·앱·최신 백업을 재확인한다. 과거 절전 복귀·메모리 부족 구간에 네트워크/응답 지연이 관찰됐으나 단일 원인으로 확정하지 않았다.

## 5. 인수인계 직전 읽기 전용 점검

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl top nodes
kubectl get deployment backend frontend redis -n devflow
kubectl get statefulset postgresql -n devflow
kubectl get pods -n devflow -o wide
kubectl get pvc -n devflow
kubectl get pods -n argocd
kubectl get application devflow-onprem -n argocd \
  -o jsonpath='{.spec.source.targetRevision}{"\n"}{.status.sync.revision}{"\n"}{.status.sync.status}{" / "}{.status.health.status}{"\n"}'
kubectl get pods -n monitoring
kubectl get pods -n tailscale
kubectl get cronjob postgresql-backup attachment-backup -n devflow
```

VirtualBox의 최종 VM RAM·CPU·디스크, 노드 디스크 여유, Helm release/revision, 실행 이미지 digest와 Secret 만료/소유자도 인수인계표에 기록한다. 출력에 원문 Secret이나 kubeconfig 인증정보를 추가하지 않는다.

## 6. 남은 작업과 제한 사항

| 항목 | 현재 판정 | 완료 조건·책임 |
|---|---|---|
| EKS → 온프레미스 지표 조회 | DNS 오류 이후 성공 근거 없음 | AWS 담당: Service·DNS·9090·Prometheus API, OWNER: 최종 프로젝트 연결·4-2/6-4 화면 |
| 최종 시연 프로젝트 일치 | 11/8 FE는 프로젝트 7에 데이터·클라우드 미연결 보고 | OWNER·FE: 실제 발표 프로젝트 ID, 저장소·환경·토큰·지표·알림 귀속 대조 |
| 팀원 초대 | 11/6 두 명 완료, AWS 담당 이메일 대기 | OWNER: 등록 이메일 확인 후 실제 초대 여부 갱신 |
| 7-1 1분 기준 | for:2m와 불일치, 미충족 | 팀: 기준 조정 합의 또는 재검증. 배너 발생 증빙도 별도 |
| 7-2 dev 명시 | AWS 유지·장애 표시 확인, 환경명 표시는 미확인 | 실제 연결 후 화면 확인 |
| 최신 이미지 rollback·DB 호환 | 절차 문서화, 실행 근거 별도 필요 | ON1·BE: 기준 릴리스·스키마를 정해 재현 결과 기록 |
| 백업 통합 앱 검증 | 행·파일 검증 완료, 복원 DB로 앱 전환 미포함 | ON1·BE: 별도 Backend에서 로그인·다운로드 검증 |
| 외부 장비 백업·etcd/PKI 복구 | 미검증 | 저장소·암호화·키 복구·재해복구 리허설 계획 |
| 최종 VM 사양·복원 DB 정리 | 최신 할당값·잔여 자원 재확인 | ON1: VirtualBox 설정과 검증 DB·디렉터리 목록 기록 후 선택 정리 |

이 목록은 11/11 문서 확인 시 확보한 근거의 판정이다. 담당자가 이후 완료한 항목은 날짜·결과·증거를 붙여 갱신한다. 코멘트와 체크박스가 다르면 테스트를 전체 통과로 단정하지 않는다.

## 7. 발표·최종 점검

발표 전 라이브는 로그인·프로젝트 선택·CI/CD·모니터링 탭을 미리 연다. 장애는 발생·안정화·해결의 날짜가 있는 캡처를 준비한다. 예약 백업 사진과 격리 복원 결과를 구분한다. 당일 5분 발표 안에서 새 장애 주입·롤백·DB 복원을 수행하지 않는다. 전체 시연의 프로젝트·환경 전환은 리허설에서 실데이터 확인 후 포함한다.

## 출처

- [온프레미스 bootstrap](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/README.md)
- [#82 ON1 결과](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6676589064)
- [#82 FE 후속 결과와 프로젝트 7](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6713484154)
