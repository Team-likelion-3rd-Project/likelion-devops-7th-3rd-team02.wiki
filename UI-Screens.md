# UI Screens

3차 DevFlow Frontend의 화면 9개입니다. 캡처는 AWS 배포 환경(https://devflowlab.net)에서 시연 데이터를 넣은 뒤 찍었습니다.

| 흐름 | 화면 |
|---|---|
| 업무 | 대시보드, 작업 보드 |
| 배포 | CI/CD |
| 운영 상태 | 모니터링 |
| 장애 | 전체 장애 |
| 공통 | 로그인, 회원가입, 소셜 로그인 콜백, 설정 |

## 1. 로그인 — /login (LoginPage)
![로그인](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/01-login.png)

이메일 로그인과 GitHub·Google 소셜 로그인을 제공합니다. 로그인 토큰은 탭마다 따로 저장되어, 새 탭에서는 다시 로그인합니다.

## 2. 회원가입 — /signup (SignupPage)

이름, 이메일, 비밀번호, 비밀번호 확인을 입력해 가입합니다. GitHub·Google로 처음 로그인하면 이 화면 없이 확인된 이메일로 계정이 만들어지고, 같은 이메일의 계정이 이미 있으면 그 계정에 연결됩니다.

## 3. 소셜 로그인 콜백 — /oauth/callback (OAuthCallbackPage)
![소셜 로그인 콜백](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/02-oauth-callback.png)

GitHub·Google 동의 후 돌아오는 화면입니다. 토큰을 저장하고 대시보드로 이동하며, 사용자가 GitHub에서 취소하면 로그인 화면에 "로그인을 취소했어요."를 보여 줍니다.

## 4. 대시보드 — /projects (DashboardPage)
![대시보드](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/03-dashboard.png)

선택한 프로젝트의 환경별 상태 카드, 내 작업, 최근 배포를 한 화면에 보여 줍니다. Prometheus가 연결되지 않은 환경은 오류 대신 "확인 불가"로 표시합니다.

![대시보드 장애 배너](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/10-dashboard-incident-banner.png)

확인이 필요한 장애가 있으면 위쪽에 배너가 나오고, 누르면 모니터링의 장애 목록으로 이동합니다. 클라우드를 연결하지 않은 프로젝트는 환경 자리에 연결 안내가 나옵니다.

## 5. 작업 보드 — /projects/:projectId/tasks (TaskBoardPage)
![작업 보드](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/04-task-board.png)

할 일, 진행 중, 완료 열과 열별 건수를 보여 줍니다. 제목 검색, 상태 칩, 담당자 필터, 정렬을 지원하고, 내가 담당인 카드에는 왼쪽 막대가 붙습니다.

![업무 상세와 첨부파일](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/05-task-detail.png)

카드를 누르면 오른쪽 상세 패널에 설명, 담당자, 첨부파일이 열립니다. 파일은 끌어다 놓거나 [파일 첨부]로 올리며(10MB 이하, 업무당 20개), 진행률을 보여 준 뒤 S3에 저장합니다. [받기]는 5분 동안만 유효한 S3 주소로 내려받습니다.

## 6. CI/CD — /projects/:projectId/cicd (CicdPage)
![CI/CD](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/06-cicd.png)

연결한 GitHub 저장소 기준으로 현재 배포(이미지 태그, 환경, 커밋), 최근 파이프라인의 5단계(Build, Test, Image, Verify, Deploy), 파이프라인 이력, 배포 이력을 보여 줍니다. 배포 이력은 Argo CD PostSync가 Webhook으로 자동 기록하며, 화면은 조회 전용입니다.

## 7. 모니터링 — /projects/:projectId/monitoring (MonitoringPage)
![모니터링 연결 안내와 장애 목록](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/07-monitoring-not-connected.png)

위쪽은 장애 목록(열린 장애, 최근 해결), 아래쪽은 운영 상태입니다. 운영 상태는 환경(dev, production)과 기간(1시간, 6시간, 24시간)을 바꿔 가며 앱 탭(요청 수, 오류율, 평균 응답 시간, 레플리카, 추이)과 인프라 탭(노드, HPA, DB, 로드밸런서)을 봅니다. 클라우드가 연결되지 않으면 오류 대신 연결 안내 하나만 보여 주고, 소유자에게는 [설정에서 연결하기] 버튼이 함께 나옵니다.

![장애 해결 확인창](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/12-incident-resolve-confirm.png)

장애마다 [확인](해결 중으로 변경), [담당자 지정], [해결]을 할 수 있고 팀원 누구나 사용할 수 있습니다. [해결]은 확인창을 한 번 거치며, 알림이 아직 울리는 중이면 다시 열릴 수 있다고 알려 줍니다.

## 8. 전체 장애 — /incidents (IncidentsPage)
![전체 장애](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/11-incidents.png)

사이드바 장애 배지를 누르면 열리는 화면으로, 참여한 모든 프로젝트의 장애를 확인 필요, 해결 중, 최근 해결(24시간)로 나눠 보여 줍니다. 칩 건수는 사이드바 배지 숫자와 같습니다.

![전체 장애 최근 해결](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/13-incidents-resolved.png)

## 9. 설정 — /projects/:projectId/settings (SettingsPage)
![설정 클라우드](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/08-settings-cloud.png)

저장소, 배포 기록, 클라우드, 장애 알림 네 항목을 연결합니다. 다른 화면의 [설정에서 연결하기]로 들어오면 해당 항목이 펼쳐진 채로 열립니다.

![클라우드 환경 추가](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/09-cloud-environment-modal.png)

클라우드 환경 추가 창에서는 환경 이름, Prometheus 주소, Kubernetes 대상(네임스페이스, 앱 Deployment), AWS 리전과 읽기 전용 역할 ARN을 넣습니다. AWS 액세스 키는 받지 않고, 저장하면 프로젝트별 ExternalId와 신뢰 정책에 넣을 값이 나옵니다.

![멤버의 설정 화면](https://raw.githubusercontent.com/wiki/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team02/images/14-settings-member.png)

연결과 토큰 발급은 소유자만 할 수 있습니다. 멤버에게는 같은 화면이 읽기 전용으로 보이고, 토큰 영역에 "토큰은 프로젝트 소유자만 발급하고 확인할 수 있어요."가 나옵니다.
