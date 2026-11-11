# ON1 — GitOps 배포·롤백

[ON1 문서 홈](ON1%E2%80%90Onprem%E2%80%90Design)

## 1. 배포 원본과 소유권

| 범위 | 관리 주체·원본 |
|---|---|
| 앱 Deployment 2·Service 2·Ingress·PostSync Job: 6개 | Argo CD `argocd/devflow-onprem`, 앱 저장소 `k8s/overlays/onprem` |
| 동기화 정책 | 고정 SHA, 운영자 수동 전체 Sync. Auto Sync·Self Heal·자동 Prune 미설정 |
| Namespace·Secret·PostgreSQL·Redis·PV/PVC | 운영자 bootstrap. 앱 Sync에 포함되지 않음 |
| Traefik·Argo CD·Prometheus·Alertmanager·Tailscale | 운영자 Helm·별도 매니페스트. 설정은 Git에 보관 |
| AWS 앱 | AWS 담당자의 Helm/GitOps 경로. 이 온프레미스 Application과 구분 |

기존 overlay README의 “5개”, “Argo CD 추후 연결”, “prod 프로필”은 초기 기록이다. 최종 파일과 실행 결과를 우선하며 현재 Backend는 `dev` 프로필이다. 설치용 `argocd/application.json`의 targetRevision도 초기 SHA가 남아 있어, 기존 Application에 그대로 재적용하면 추적 커밋이 과거로 바뀐다. 적용 전에 운영자가 목표 SHA를 대조한다.

## 2. 확인한 릴리스

| 구분 | 값 |
|---|---|
| 검증한 GitOps 커밋 | `3ed8e37eb7902904c800e99efe863393957136f2` (#90) |
| Backend 이미지 기준 커밋 | `9f72deab85343bfc99f0abdc14ac7e1547dc22d6` |
| Backend digest | `sha256:5e10574f26b8a8013f6b7331195d362bb5d5f78acea49f13e30554c5f9311dd1` |
| Frontend digest | `sha256:4739dea8cd614c81ef6ba1833b192566144b6b603bf3db7dcc8b325d2a16c06c` |
| Backend pipelineId | `41397977596` |

GitOps 커밋은 배포 설정의 버전이고 이미지 기준 커밋은 앱 빌드의 식별자다. 둘이 다를 수 있다. 실제 실행 이미지는 개별 YAML의 오래된 태그가 아니라 Kustomize의 `newName`·`digest` 변환 결과와 Pod imageID를 대조한다.

확인한 이미지 빌드는 GitHub Actions의 `Container Images`에서 GitHub-hosted runner를 사용한다. PR 빌드 검사와 develop 게시를 구분하며 경로 필터가 있어 모든 문서 커밋이 새 이미지를 만들지는 않는다. 온프레미스 수동 Sync와 “push 즉시 자동 배포”는 같은 의미가 아니다.

## 3. 배포 절차

1. DB 스키마 호환성, 최근 백업, 세 노드·DB·Redis·PVC 상태와 변경 창을 확인한다. Backend는 1 replica·Recreate로 중단이 생길 수 있다.
2. 이미지 변경이면 `kustomization.yaml` digest와 Job의 `RELEASE_IMAGE_DIGEST`, `RELEASE_COMMIT_SHA`, `pipelineId`를 함께 갱신해 PR로 리뷰한다.
3. 머지된 목표 SHA를 체크아웃하고 `kubectl kustomize k8s/overlays/onprem`으로 렌더링한다. Secret 값은 렌더링 산출물에 포함하지 않는다.
4. 서버 dry-run·차이를 검토한다. PostSync는 같은 이름의 완료 Job이 남아 있으면 immutable 충돌이 날 수 있어, **검사본에서 Job 이름을 고유한 preflight 이름으로 바꾸고 훅 annotation을 제거**해 dry-run만 한다. 실제 Job 생성·실행을 대신하지 않는다.
5. AppProject의 `batch/Job` 허용과 AWS 프로젝트용 Secret 참조를 확인한다.
6. Argo CD의 targetRevision을 목표 SHA로 바꾸고 비교가 끝날 때까지 기다린다. 추적 SHA와 비교 SHA가 같아진 뒤 전체 변경을 검토한다.
7. **전체 Sync**를 실행한다. 선택 리소스 Sync에서는 PostSync 훅이 실행되지 않는다.
8. 앱 rollout·`Synced / Healthy / Succeeded`, Job Complete, readiness, 실행 이미지, AWS 배포 이력을 확인한다.

사전 검사에서 YAML 문서 여러 개를 JSON 단일 문서로 읽어 `JSONDecodeError: Extra data`가 발생한 이력이 있다. YAML은 `safe_load_all` 등 문서 스트림 방식으로 처리하고 빈 문서를 제외한다. 파싱 오류가 해결된 뒤 서버 dry-run이 통과했으며, 이를 실제 배포 성공과 혼동하지 않는다.

### 배포 후 읽기 전용 점검: CP

```bash
kubectl get application devflow-onprem -n argocd \
  -o jsonpath='{.spec.source.targetRevision}{"\n"}{.status.sync.revision}{"\n"}{.status.sync.status}{" / "}{.status.health.status}{"\n"}{.status.operationState.phase}{"\n"}'
kubectl rollout status deployment/backend -n devflow --timeout=300s
kubectl rollout status deployment/frontend -n devflow --timeout=300s
kubectl get job devflow-backend-deployment-record -n devflow
kubectl logs -n devflow job/devflow-backend-deployment-record --pod-running-timeout=60s
kubectl get pods -n devflow -l app=backend \
  -o jsonpath='{range .items[*].status.containerStatuses[*]}{.imageID}{"\n"}{end}'
```

readiness만 정상인 것을 모든 기능 정상으로 판정하지 않는다. 로그인·대표 조회·첨부 읽기 등 변경 범위의 smoke test를 함께 실행한다.

## 4. PostSync와 중복 방지

Job은 온프레미스 Backend readiness를 확인한 뒤 AWS의 `https://devflowlab.net/api/webhooks/deployments`에 `environment=dev`, `service=backend`로 전송한다. `devflow/devflow-aws-project-webhooks`의 `deployment-token`을 참조하며, 인증 헤더를 curl 설정 표준입력으로 전달한다.

- `backoffLimit=0`, 실행 제한 120초, `BeforeHookCreation`으로 다음 전체 Sync 전에 이전 Job 정리.
- 11/6 최초 자동 전송과 재동기화 모두 이력 ID `3` 유지. 화면 시각만 09:25 → 09:27로 변경.
- 앞선 수동 검증 이력 ID `2`는 별도 유지.
- 같은 프로젝트에서 같은 `pipelineId + service`를 사용하는 재전송은 기존 기록을 갱신한다. 모든 이벤트의 영구 중복 방지를 보장하는 설명은 피한다.
- 훅 실패는 이미 반영된 Deployment를 자동 rollback하지 않는다. AWS 수신 실패와 앱 실패를 구분한다.
- 전송 결과가 불명확하면 AWS 이력을 먼저 확인하고 재실행한다.
- Frontend 자동 기록·AWS production 배포 기록은 이 Job 범위가 아니다.

## 5. 롤백 기준과 절차

기준: startup/readiness 정상화 실패, 새 digest 불일치, 로그인·필수 API 실패 또는 변경 후 기능 회귀. rollout 실패만 보고 DB·노드·Secret 문제를 이미지 회귀로 단정하지 않는다.

1. 다음 배포를 중단하고 실패 SHA·digest·증상·로그·DB migration을 기록한다.
2. 직전 정상 이미지와 현재 DB 스키마의 호환성을 Backend 담당자와 확인한다.
3. 복구할 변경만 `git revert`하거나 이전 digest·대응 메타데이터로 복구하는 새 커밋을 PR로 만든다. 다른 변경까지 취소하는 임의의 전체 revert는 피한다.
4. Argo CD가 고정 SHA를 추적하므로 **복구 커밋으로 targetRevision을 갱신**한다. Git revert만으로 클러스터는 바뀌지 않는다.
5. 전체 Sync 후 실제 digest·readiness·사용자 기능·기존 데이터와 PostSync 기록을 확인한다.
6. 긴급 수동 변경을 했다면 Git과 실행 상태를 일치시키고 이슈에 남긴다.

`kubectl rollout undo`를 기본 GitOps 롤백으로 삼지 않는다. Helm 플랫폼 변경은 당시 전체 values와 고정 차트 버전을 기준으로 별도 복구한다. 앱 이미지 rollback, Helm 설정 rollback, PostgreSQL 데이터 복원, Flyway migration 되돌리기는 서로 다른 작업이다.

## 6. 검증 범위

고정 SHA 전체 Sync와 PostSync 재전송은 실제 확인했다. 이 문서의 롤백 절차가 최신 이미지 회귀·파괴적 DB migration 복구·노드 유실 복구까지 실행 완료됐다는 뜻은 아니다. 초기 Git 설정 변경·되돌리기 계획만으로 이미지 롤백 검증을 완료 처리하지 않는다. 해당 실행 로그가 추가되면 별도 날짜와 함께 판정을 갱신한다.

## 출처

- [Application·AppProject·설치 정책](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/README.md)
- [실제 overlay](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/tree/3ed8e37eb7902904c800e99efe863393957136f2/k8s/overlays/onprem)
- [PostSync 명세](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/argocd/DEPLOYMENT-WEBHOOK.md)
- [#90](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/pull/90) · [실제 동기화 결과](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6676589064)
