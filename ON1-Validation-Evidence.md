# ON1 — 검증 결과와 근거

[ON1 문서 홈](ON1%E2%80%90Onprem%E2%80%90Design)

작성일 2026-11-11. 아래 날짜는 실제 검증일이며 문서 수정일과 다르다. “설정 존재”, “실제 실행”, “사용자 화면 확인”을 구분한다.

## 1. 검증 대장

| 날짜 | 항목 | 확인 범위·결과 | 한계 |
|---|---|---|---|
| 10/19 | 3노드·앱·로컬 PV | Ready·노드 간 통신·Ingress·DB Pod 재생성 데이터 유지 | 노드 디스크 유실 복구 아님 |
| 10/20 | Redis 장애·앱 관측 | Redis 중단 중 readiness·모니터링 HTTP 200, 복구 PONG | summary 10.30초 지연; GitHub 403 한도 문제는 별도 |
| 10/20 | 온프레미스 자체 지표 화면 | Prometheus 대상 6개 up, 앱·노드 실데이터 | AWS 프로젝트에서 조회한 결과 아님 |
| 10/26 | DB 정기 백업 수동 시험 | Job·SHA·별도 DB 복원, Flyway V1~V7 | 이때의 최신 migration은 7 |
| 11/2 | 첨부 저장·Pod 교체 | 업로드·다운로드·Pod 교체 후 SHA 일치·삭제 | worker-01 로컬 볼륨 한계 |
| 11/2 | 첨부 백업·복원 | 테스트 본문 복원·SHA·Windows 사본 일치 | 같은 노트북; 오프사이트 아님 |
| 11/3 | 예약 백업 | DB 18:00·첨부 18:10 실제 Job Complete·SHA OK | DB·파일 시점 차이 존재 |
| 11/5 | AWS 배포 기록 수동 전송 | readiness 200, Webhook success, ID 2 표시 | 신규 이미지 배포 아님 |
| 11/5 | AWS 알림 시험 | Alertmanager 직접 주입·종료·안정화·수동 해결 | Prometheus 실제 장애 감지는 다음날 검증 |
| 11/6 | #90 전체 Sync | GitOps SHA 3ed8e37, Synced / Healthy / Succeeded, Job Complete | 수동 시작, 자동 Sync 아님 |
| 11/6 | 같은 릴리스 재동기화 | ID 3 유지, 09:25 → 09:27 갱신, 중복 행 없음 | project·pipelineId·service 대응 범위 |
| 11/6 | 실제 Backend 장애 | AWS 수신·배지·확인·담당자·복구·안정화·수동 해결 | 1분 기준 미충족, 발생 배너 증거 미확인 |
| 11/6 | 복구 후 상태 | Available 1/1·readiness UP/200·Synced/Healthy·열린 장애 0 | 단일 시험 결과, SLA 아님 |
| 11/6 | DB·첨부 격리 복원 | 프로젝트 2·업무 3·첨부 1 전체 행 일치, 파일 SHA 일치, Flyway V1~V8 | AWS RDS/S3·복원 앱 화면 제외 |

## 2. 주요 식별자

- 검증한 GitOps 커밋: `3ed8e37eb7902904c800e99efe863393957136f2`.
- 기존 앱 이미지의 기준 커밋: `9f72deab85343bfc99f0abdc14ac7e1547dc22d6`.
- PostSync Job: `devflow/devflow-backend-deployment-record`.
- 실제 장애 기록: `/home/devflow/onprem-setup/validation/aws-backend-alert-20261106024635`.
- 통합 복원 기록: `/home/devflow/onprem-setup/validation/restore-20261106003222`.
- 복원 DB: `devflow_restore_20261106_003601`.
- 복원 디렉터리 당시 경로: `restored-files-HlVPOY`（위 복원 기록 경로 아래）.

## 3. 증빙 보관 원칙

원본 명령 출력·날짜·대상 환경·프로젝트 ID·이미지·Job 식별자를 함께 보관한다. Wiki에는 비밀값·개인정보·DB 데이터 원문을 올리지 않는다. 화면 캡처가 필요하면 토큰·계정번호 등 노출 범위를 검토하고 해당 날짜·단계 캡션을 붙인다.

발표 제출 묶음에는 `01-cluster.png`, `02-aws-cicd.png`, `03-incident-open.png`, `04-incident-stable.png`, `05-incident-resolved.png`, `06-scheduled-backup.png`가 있다. 이 문서는 이미지 파일을 GitHub에 새로 게시하지 않으며, 해당 캡처를 첨부하려면 날짜·환경이 맞는 검증 기록에 연결한다. 복원은 예약 백업 이미지 하나로 입증하지 않는다.

## 4. 근거 링크

- [10/19 구축 기록](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/blob/3ed8e37eb7902904c800e99efe863393957136f2/docs/onprem/validation-20261019.md)
- [#79 첨부·메트릭 릴리스](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/pull/79)
- [#80 첨부 백업·복원 절차](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/pull/80)
- [#90 AWS Webhook 연동](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/pull/90)
- [#82 ON1 통합 결과·시간 기준](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6676589064)
- [#82 초기 API 점검](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6653413685)
- [#82 FE 후속 결과](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/issues/82#issuecomment-6713484154)

기존 저장소 README에는 작성 당시의 “확인 필요”와 과거 프로필·리소스 수가 남아 있다. 해당 부분의 최신 실제 결과는 이 검증 대장의 날짜와 #82 코멘트를 함께 참고한다. 미검증 항목은 [인수인계 문서](ON1-Operations-Handover)에 모았다.
