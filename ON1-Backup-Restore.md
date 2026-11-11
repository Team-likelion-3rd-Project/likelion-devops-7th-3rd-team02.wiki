# ON1 — 백업·복원 운영

[ON1 문서 홈](ON1%E2%80%90Onprem%E2%80%90Design)

## 1. 대상과 보관 정책

| 대상 | PostgreSQL | 로컬 첨부파일 |
|---|---|---|
| CronJob / namespace | `postgresql-backup` / devflow | `attachment-backup` / devflow |
| 예약 / timeZone | `0 18 * * *` / Asia/Seoul | `10 18 * * *` / Asia/Seoul |
| 현재 Git 설정 | suspend=false, concurrencyPolicy=Forbid | suspend=false, concurrencyPolicy=Forbid |
| 실행 노드 | onprem-worker-02 | onprem-worker-01 |
| 원본 | devflow DB의 public 스키마 | worker-01 `/srv/devflow/attachments` |
| 형식 | pg_dump custom archive + SHA-256 | tar.gz + SHA-256 |
| 백업 경로 | `/srv/devflow/postgresql-backups` | `/srv/devflow/attachment-backups` |
| PVC / 선언 용량 | postgresql-backup-data / 1Gi | attachment-backup-data / 3Gi |
| 보관 | 새 백업 검증 후 7일보다 오래된 파일 정리 | 새 백업 검증 후 최근 아카이브 3개 유지 |
| 지연 허용 / 실행 제한 / 재시도 | 3600초 / 600초 / backoffLimit=1 | 3600초 / 300초 / backoffLimit=0 |
| 실행 계정 | UID/GID 999, 비root | UID/GID 0, 원본 0700 접근 목적 |

Job 이력 보관 개수와 실제 백업 파일 보관 정책은 다르다. 수동 백업도 파일 정리 대상에 포함되므로 필요한 증거 파일은 먼저 별도 보호한다. 양쪽 PV는 Retain이며 선언 용량은 실제 디렉터리 쿼터가 아니다.

첨부 원본은 readOnly 마운트하고 백업 컨테이너는 권한 상승 금지·capabilities ALL 제거·읽기 전용 root filesystem·ServiceAccount 토큰 미마운트로 제한했다. root 실행이 host 전체 관리 권한을 부여했다는 뜻은 아니며, 원본 디렉터리 소유권 개선은 후속 과제다.

## 2. 예약 실행의 실제 결과

11/3 18:00·18:10 KST 예약 Job 모두 Complete, 아카이브 체크섬 OK를 확인했다. 11/6 오전 확인한 최근 성공은 DB `2026-11-05T09:00:08Z`, 첨부 `2026-11-05T09:10:06Z`였다. 과거 기록을 오늘의 마지막 성공 시각으로 재사용하지 않는다.

```bash
kubectl get cronjob postgresql-backup attachment-backup -n devflow \
  -o custom-columns='NAME:.metadata.name,SUSPEND:.spec.suspend,ACTIVE:.status.active[*].name,LAST_SUCCESS:.status.lastSuccessfulTime'
kubectl get jobs -n devflow --sort-by=.metadata.creationTimestamp
kubectl get pvc -n devflow
```

실패 시 Job 이벤트·로그, 원본 접근, PVC Bound, 디스크 여유, DB 인증·네트워크, 예약 시 VM 실행 여부를 확인한다. 실패 Pod가 오래 남아 있다는 사실과 최근 예약 백업 실패는 구분한다.

## 3. 수동 백업: CP 터미널

예약 시각과 다른 수동 Job이 겹치지 않는지 먼저 확인한다. `Forbid`는 CronJob의 예약 생성 사이에 적용되며 별도로 만든 수동 Job을 자동 직렬화하는 장치가 아니다. 데이터 변경을 멈춘 DB·파일 세트 검증에서는 변경 통제가 유지되는 동안 아래 두 작업을 순서대로 실행한다.

```bash
(
  set -eu
  stamp=$(date -u +%Y%m%d%H%M%S)
  db_job="postgresql-backup-restore-check-$stamp"
  file_job="attachment-backup-restore-check-$stamp"
  kubectl create job -n devflow "$db_job" --from=cronjob/postgresql-backup
  kubectl wait -n devflow "job/$db_job" --for=condition=complete --timeout=600s
  kubectl logs -n devflow "job/$db_job"
  kubectl create job -n devflow "$file_job" --from=cronjob/attachment-backup
  kubectl wait -n devflow "job/$file_job" --for=condition=complete --timeout=300s
  kubectl logs -n devflow "job/$file_job"
)
```

백업 파일명은 UTC다. `wait` 실패·timeout이면 로그를 확인하고 중단한다. Job 성공·파일 크기·SHA-256·복원 검증을 각각 확인한다. 백업 성공 로그 하나만으로 복구 가능성을 완료 처리하지 않는다.

## 4. 격리 복원 런북

### 전제

- 신뢰할 수 있는 본 프로젝트 백업을 선택하고 원본 노드와 CP 복사본 양쪽에서 `sha256sum -c`를 확인한다.
- 원본 DB·첨부의 기준 행과 파일 목록·체크섬을 같은 변경 통제 구간에 보존한다. 증거에는 사용자 데이터가 포함될 수 있어 비공개 경로에 둔다.
- PostgreSQL 관리자 접근과 `devflow_app` 역할, 호환되는 pg_restore 버전을 준비한다. public 스키마 백업에는 역할·비밀번호가 포함되지 않는다.
- CP의 보호된 작업 경로에서 실행하며 DB 접속 비밀번호를 명령행이나 Git에 넣지 않는다. 아래는 **새 검증 DB 전용 절차**다. 이 문서 작성 중 재실행한 결과가 아니다.

### DB: 새 이름 생성·복원

아래 블록은 백업 경로를 숨김 입력하고 고유 검증 DB를 새로 만든다. 기존 DB가 있거나 다른 이름이면 중단한다. PostgreSQL Pod의 로컬 관리자 인증이 사용 가능한 환경을 전제로 하며 인증 실패 시 접속 방식을 담당자와 확인한다.

```bash
(
  set -eu
  printf '검증할 dump 절대 경로: '
  read -r -s dump_path
  printf '\n'
  case "$dump_path" in /*) ;; *) echo "절대 경로가 필요합니다."; exit 1 ;; esac
  test -s "$dump_path"
  test -s "$dump_path.sha256"
  (cd "$(dirname "$dump_path")" && sha256sum -c "$(basename "$dump_path").sha256")
  restore_db="devflow_restore_$(date -u +%Y%m%d_%H%M%S)"
  case "$restore_db" in devflow_restore_[0-9]*) ;; *) exit 1 ;; esac
  kubectl exec -n devflow postgresql-0 -- \
    createdb -U postgres -T template0 -O devflow_app "$restore_db"
  # 새 DB의 빈 public만 제거. CASCADE 사용 금지, 실패하면 중단.
  kubectl exec -n devflow postgresql-0 -- \
    psql -U postgres -d "$restore_db" -v ON_ERROR_STOP=1 -c 'DROP SCHEMA public;'
  kubectl exec -i -n devflow postgresql-0 -- \
    pg_restore -U postgres -d "$restore_db" --no-owner --role=devflow_app \
    --no-privileges --single-transaction --exit-on-error < "$dump_path"
  kubectl exec -n devflow postgresql-0 -- \
    psql -U postgres -d "$restore_db" -v ON_ERROR_STOP=1 \
    -c 'SELECT current_database();' \
    -c 'SELECT version,success FROM flyway_schema_history ORDER BY installed_rank;' \
    -c 'SELECT (SELECT count(*) FROM projects) AS projects,(SELECT count(*) FROM tasks) AS tasks,(SELECT count(*) FROM task_attachments) AS attachments;'
  printf '복원 검증 DB: %s\n' "$restore_db"
)
```

건수만 비교하지 않고 projects·tasks·task_attachments의 전체 행을 정렬해 기준과 비교한다. 필요하면 users·memberships 등 복구 대상 테이블도 추가한다. Owner·제약조건·Flyway 상태를 검사한다. 기존 스키마나 운영 DB에서 `DROP SCHEMA`·`--clean`을 실행하지 않는다.

### 파일: 운영 디렉터리와 분리

1. CP 또는 보호된 복원 호스트에서 아카이브·체크섬을 검증한다.
2. `tar -tzf`로 목록을 확인한다. 절대 경로·`..` 경로·의심스러운 링크가 있으면 해제하지 않는다.
3. `umask 077`과 `mktemp -d`로 새 디렉터리를 만든다. 운영 `/srv/devflow/attachments`는 대상이 아니다.
4. 신뢰된 백업만 새 경로에 해제하고 파일 목록·크기·SHA-256을 원본 기준과 비교한다.
5. DB의 `storage_key`가 복원 파일에 대응하는지 확인한다. 실제 앱 검증이 필요하면 별도 Backend를 복원 DB·복원 파일 경로에 연결해 다운로드를 확인한다.
6. 검증 DB·파일·로그를 기록한 뒤 유지 또는 정리한다. 운영 연결 전환은 별도 복구 작업으로 결정한다.

## 5. 11/6 통합 복원 결과

| 확인 | 실제 결과 |
|---|---|
| 수동 백업 Job | DB 6초, 파일 5초, 모두 Complete |
| 복사 무결성 | 노드에서 CP로 복사 전후 SHA-256 일치 |
| 복원 DB | `devflow_restore_20261106_003601` |
| DB 비교 | 프로젝트 2·업무 3·첨부 1의 전체 행 데이터 일치 |
| Flyway | V1~V8 모두 success=true |
| 첨부파일 | 목록·SHA-256 일치 |
| 원본 영향 | 운영 devflow DB와 원본 파일 덮어쓰기 없음 |
| 증거 경로 | `/home/devflow/onprem-setup/validation/restore-20261106003222` |

11/2에는 50바이트 테스트 첨부의 별도 복원과 Windows 사본 SHA-256도 확인했다. 11/6 결과와 날짜·범위를 구분한다. 11/6 복원 DB로 로그인·파일 다운로드까지 수행한 결과는 아니다.

## 6. 일관성·RPO·RTO와 한계

- DB는 18:00, 파일은 18:10 별도 실행이다. 동시점 스냅샷이 아니며 중간 업로드·삭제로 메타데이터와 본문이 어긋날 수 있다. 11/6에는 변경을 통제한 상태에서 세트를 만들었다.
- 일일 예약은 매일 성공하고 복사본이 유효하다는 조건에서 약 24시간 RPO를 목표로 할 수 있지만 보장 SLA가 아니다. VM 중지·실패·전송 누락이면 늘어난다.
- 백업 Job 6초·5초는 백업 작업 시간이다. 전체 DB·앱 복구 RTO 측정값이 아니다.
- DB 원본은 worker-01, dump는 worker-02에 있으나 같은 노트북이다. 첨부 원본·백업은 같은 worker-01 디스크다. Windows 사본도 같은 PC라 오프사이트 백업이 아니다.
- etcd snapshot, PKI, Secret 원본, 역할·권한 전체, AWS RDS·S3 재해복구는 이 검증 범위 밖이다.
- 파일 3개 초과 자동 정리, 대용량, 디스크 유실 후 복구, 외부 저장소 전송·암호화는 추가 검증이 필요하다.

## 출처

- [DB 백업 매니페스트](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/backup/postgresql-backup.yaml) · [DB 복원 원칙](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/backup/README.md)
- [첨부 백업 매니페스트](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/attachments/attachment-backup.yaml) · [첨부 백업 문서](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/k8s/bootstrap/onprem/attachments/BACKUP.md)
- [#80](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/pull/80) · [#82 실제 복원 결과](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6676589064)
