# 방명록 (DevOps) - 파이프라인 완주 기록

- 이름: 유가이 아델 / 학번: 202444908
- GitHub: Yuuhwn / 저장소: https://github.com/Yuuhwn/devops
- 발표 자료: `project/devops_project.pdf`

## 0. 발표 안내 필수 항목 체크

| 항목 | 어디에 |
|---|---|
| 13주차까지 완료 | `week09/` ~ `week13/`, 저장소 루트 `argocd-application.yaml` |
| 결과 (약 30초) | 발표 2쪽, 이 README 6장 |
| 실패담: 증상 → 확인 → 원인 → 조치 → 배운 점 | 발표 3~5쪽 (실패 3개), 이 README 7장 (5개) |
| 에러 메시지·명령 결과 캡처 | 발표 각 쪽, `project/images/` |
| 발표 자료 제출 2곳 | 과제 제출 페이지 + `~/devops/project/devops_project.pdf` |

## 1. 아키텍처

```
코드 ──git push──▶ GitHub (저장소)
                    │ PR + Branch Protection (build 검사 필수)
                    ▼
GitHub Actions ──Lint & Test & Build──▶ ghcr.io/yuuhwn/guestbook:<커밋 해시>
                    │
                    │ deployment.yaml의 image: 태그를 바꾸는 PR
                    ▼
Argo CD (argocd 네임스페이스) ──Git 감시 → 자동 Sync (prune, selfHeal)
                    │
┌──────────────────── Kubernetes (minikube) ───────────────────────────┐
│  [Service: guestbook, NodePort 30080]                                │
│        │ selector: app=guestbook                                     │
│  [Deployment: guestbook, replicas 2] ── Pod ── Pod ◀── ConfigMap,    │
│        │                                                Secret      │
│  [Service: redis, ClusterIP] ── [Deployment: redis] ── Pod           │
└──────────────────────────────────────────────────────────────────────┘
                    ▲
사용자 ──브라우저──┘
```

배포 흐름: **코드 PR → 머지 → GitHub Actions → GHCR 이미지 게시 → 이미지 태그 변경 PR → Argo CD → Kubernetes 배포**

## 2. 기술 스택

| 분류 | 사용한 것 |
|---|---|
| 앱 | Python 3.12 / Flask, Redis 7 |
| 컨테이너 | Docker, Docker Compose (로컬), ghcr.io |
| 오케스트레이션 | Kubernetes (minikube, docker 드라이버), kubectl |
| CI | GitHub Actions (ruff, unittest, docker buildx, linux/amd64·arm64) |
| CD / GitOps | Argo CD v3.6 (automated, prune, selfHeal) |
| 협업 | Git, GitHub PR, Branch Protection (Require status checks: build) |
| 개발 환경 | Windows + WSL (Ubuntu) |

## 3. 실행 방법

```bash
# 1. 클러스터 켜기
minikube start --driver=docker

# 2. 저장소 받기
gh repo clone Yuuhwn/devops
cd devops/guestbook

# 3. Secret 만들기 (secret.yaml은 Git에 없음)
cp k8s/secret.yaml.example k8s/secret.yaml
nano k8s/secret.yaml          # CHANGE_ME → 원하는 비밀번호

# 4. 배포
kubectl apply -f k8s

# 5. 확인: guestbook Pod 2개, redis Pod 1개
kubectl get pods

# 6. 접속
minikube service guestbook
```

GitOps로 관리하려면 (Argo CD 설치 후):

```bash
cd ~/devops
kubectl apply -f argocd-application.yaml
kubectl get application -n argocd     # Synced / Healthy
```

## 4. 배포 절차

1. `feature/...` 브랜치에서 코드 수정 → PR
2. PR에서 CI: Lint → Test → Build (푸시 안 함). `build`가 통과해야 머지 가능
3. 머지 → main에서 CI: Lint → Test → Build → `ghcr.io/yuuhwn/guestbook:<커밋 해시 7자리>` 게시
4. `ops/image-<태그>` 브랜치에서 `guestbook/k8s/deployment.yaml`의 `image:`를 새 태그로 수정 → PR → 머지
5. Argo CD가 Git 변경을 감지 (약 3분, 또는 Refresh) → 롤링 업데이트
6. 문제가 생기면 `git revert` → PR → 머지 (`kubectl rollout undo`는 selfHeal이 Git 상태로 되돌림)

## 5. 설정

| 리소스 | 내용 | Git |
|---|---|---|
| ConfigMap `guestbook-config` | `APP_TITLE`, `THEME_COLOR`, `REDIS_HOST=redis`, `REDIS_PORT="6379"` | O (`configmap.yaml`) |
| Secret `guestbook-secret` | `REDIS_PASSWORD` | X (`secret.yaml`은 `.gitignore`, `secret.yaml.example`만 `CHANGE_ME`로) |
| Deployment `guestbook` | `envFrom`(ConfigMap+Secret), requests 64Mi/100m, limits 128Mi/500m, liveness `/healthz`, readiness `/readyz` | O |
| Deployment + Service `redis` | `--requirepass $(REDIS_PASSWORD)`, ClusterIP 6379 | O (`redis.yaml`) |
| Application `guestbook` | repo `Yuuhwn/devops`, path `guestbook/k8s`, `prune`, `selfHeal` | O (저장소 루트 `argocd-application.yaml`) |

- Secret은 암호화가 아니라 base64 인코딩 → `base64 -d`로 누구나 읽을 수 있어서 Git에 올리지 않음

## 6. 결과

| Argo CD 등록 (Synced / Healthy) | `kubectl get application` |
|---|---|
| ![](images/01-argocd-synced.png) | ![](images/02-get-application.png) |

**Git만 바꿔서 replicas 2 → 4** (kubectl scale 안 함)

![](images/03-replicas-4.png)

**selfHeal**: `kubectl scale --replicas=10` → Argo CD가 Git대로 4개로 되돌림

| 터미널 | Argo CD |
|---|---|
| ![](images/04-selfheal-pods.png) | ![](images/05-selfheal-argocd.png) |

**새 이미지 배포**: 제목 PR → CI가 `f18cef5` 게시 → 태그 PR → Argo CD 롤링 업데이트

| Argo CD (`배포: f18cef5`) | 브라우저 |
|---|---|
| ![](images/06-argocd-deploy-f18cef5.png) | ![](images/07-browser-cicd.png) |

**설정만 바꾸기 (PR #38)**: `configmap.yaml`의 `APP_TITLE: "Yuuhwn의 방명록"`, `service.yaml`의 `nodePort: 30081` → Argo CD Sync → `rollout restart`

| Argo CD (`설정 변경 … (#38)`) | nodePort 30081 |
|---|---|
| ![](images/15-argocd-settings-pr.png) | ![](images/14-nodeport-30081.png) |

![](images/13-browser-my-name.png)

- 이미지는 그대로, 설정만 바꿔서 제목이 **Yuuhwn의 방명록 CI/CD** (Build once, run anywhere)
- `192.168.49.2:30081`은 minikube 노드(도커 컨테이너) 안의 주소라 Windows에서 바로 열 수 없음 → `minikube service`가 만든 터널 `127.0.0.1:…`로 접속
- 포트 흐름: 브라우저 → 터널 → nodePort 30081 → Service port 80 → Pod targetPort 5000

**설정 바꿔서 진행 체크 (11주차 53쪽)**

| 항목 | 한 것 |
|---|---|
| APP_TITLE 본인 이름 | ✓ `Yuuhwn의 방명록` (ConfigMap PR) |
| replicas 수정 | ✓ 2 → 4 (Git), 10 → 4 (selfHeal) |
| 포트 바꾸기 | ✓ nodePort 30080 → 30081 |
| THEME_COLOR 변경 | ✓ 11주차 `#16a34a` → `#e11d48` |
| Probe 경로 틀리게 → 원복 | ✓ 11주차 `/devops` → 404, RESTARTS 증가 → `apply`로 원복 |
| 코드 수정 → 빌드·푸시 → 새 태그 | ✓ `CI/CD` 제목 → `f18cef5` |

**main 보호**: 직접 푸시 거부 / 검사 실패 PR 머지 차단

| 푸시 거부 | PR 차단 |
|---|---|
| ![](images/11-push-rejected.png) | ![](images/12-pr-blocked.png) |

## 7. 트러블슈팅 기록 (증상 → 확인 → 원인 → 조치 → 결과)

### 1. PR은 통과, main은 실패 (403)
- **증상**: PR 검사는 초록✓, 머지 후 main 실행만 빨간X
- **확인**: `gh run view --log-failed` → `denied: permission_denied: write_package`
- **원인**: 6주차에 CLI로 만든 `guestbook` 패키지가 `devops` 저장소와 연결되어 있지 않음
- **조치**: Package settings → Manage Actions access → `devops` Role **Write** → `gh run rerun --failed`
- **결과**: 빌드 & 푸시 성공, `74270fb` 이미지 게시. PR은 푸시를 안 해서 권한 문제가 숨어 있었다

![](images/08-actions-403.png)

### 2. set image가 멈춤 (존재하지 않는 태그)
- **증상**: `kubectl rollout status`가 `1 out of 2 new replicas...`에서 멈춤
- **확인**: `kubectl get pods` → 새 Pod `ImagePullBackOff`
- **원인**: 고장 → 되돌리기 PR이라 `guestbook/` 최종 변경 없음 → `paths` 조건 불일치 → 워크플로 미실행 → 그 해시의 이미지가 없음
- **조치**: 성공한 main 실행의 해시 `74270fb`로 다시 `set image`
- **결과**: `successfully rolled out`. git push ≠ 이미지 생성, 배포 전에 태그가 레지스트리에 있는지 확인

![](images/09-set-image-fixed.png)

### 3. 브랜치와 태그 이름이 같음
- **증상**: `git push -u origin week11` → `src refspec week11 matches more than one`
- **확인**: 에러 메시지, `git tag`, `git branch`
- **원인**: week11 브랜치에서 머지 전에 `git tag week11`을 만들어 이름이 겹침
- **조치**: `git tag -d week11` → `git push -u origin refs/heads/week11` → 머지 후 main에 태그
- **결과**: 이후 보고서 브랜치는 `week12-report`, `ops/...`처럼 태그와 다른 이름 사용

![](images/10-tag-branch-error.png)

### 4. Git은 4인데 Pod는 2개 (Argo CD)
- **증상**: `replicas: 4` PR을 머지했는데 `kubectl get pods`는 2개
- **확인**: `git show origin/main:guestbook/k8s/deployment.yaml | grep replicas` → 4 / `gh pr list` → 열린 PR 없음
- **원인**: Argo CD는 약 3분 간격으로 Git을 확인 → 아직 새 커밋을 못 봄
- **조치**: `kubectl -n argocd annotate application guestbook argocd.argoproj.io/refresh=normal --overwrite` (또는 화면의 Refresh)
- **결과**: 곧바로 4개. "머지했는데 안 바뀐다"면 3분, main, path부터 확인

### 5. ConfigMap을 바꿨는데 제목이 그대로
- **증상**: `APP_TITLE`을 바꾸고 `rollout restart`까지 했는데 화면은 `방명록 (k8s)` 그대로
- **확인**: `git show origin/main:guestbook/k8s/configmap.yaml | grep APP_TITLE` → 옛 값 / `kubectl get svc guestbook` → 아직 30080
- **원인**: 설정 변경 PR이 아직 main에 머지되지 않은 상태에서 Pod만 재시작 → 옛 ConfigMap을 다시 읽음
- **조치**: PR 머지 → Argo CD Refresh → ConfigMap이 새 값인지 확인한 **뒤에** `rollout restart`
- **결과**: `Yuuhwn의 방명록 CI/CD`. 순서가 중요: Git → Argo CD Sync → 확인 → 재시작

### 그 밖에
- `connection refused 127.0.0.1:…` → Docker Desktop 실행 후 `minikube start`
- `deployment.yaml`의 `ghcr.io/내아이디/...` → `ghcr.io/yuuhwn/...` (ghcr.io는 소문자만)
- Actions 탭이 비어 있음 → PR이 만들어지지 않았음 → `build.yml`을 저장소 루트 `.github/workflows/`에 다시 작성 후 PR
- 푸시 직후 `gh pr checks`가 옛 결과 / `no checks reported` → 실행 등록 전이라 15초 기다린 후 확인
- Argo CD 설치 직후 `CreateContainerConfigError` → 설정이 만들어지기 전에 Pod가 먼저 떠서 생긴 일시적 상태, 1분 후 전부 Running

## 8. 12주차 방식과 13주차 방식 비교 (직접 해 본 결과)

| | 12주차: `kubectl set image` (손으로) | 13주차: Argo CD (GitOps) |
|---|---|---|
| 배포하는 사람 | 나 (터미널에서 직접 명령) | Argo CD (나는 PR merge만) |
| 기록 | 내 터미널에만 남음 | PR과 commit으로 Git에 남음 (#29 ~ #38) |
| 되돌리기 | `kubectl rollout undo` (10주차에 해 봄) | `git revert` → PR (예: replicas 4 → 2) |
| 누가 손으로 바꾸면 | 그대로 남음 | selfHeal이 Git대로 되돌림 (replicas 10 → 4, 몇 초) |
| 반영까지 시간 | 명령 즉시 | merge 후 최대 약 3분 (Refresh로 바로 가능) |
| 실수했을 때 | 없는 tag → ImagePullBackOff (실패 2) | 같은 실수면 Synced + Degraded, Git을 고쳐야 함 |

## 9. 장점 · 단점 · 한계

**장점**
- 모든 변경이 PR로 Git에 남는다: replicas, image tag, APP_TITLE, nodePort 전부 PR (#30, #33, #38)
- 손으로 바꾼 것은 자동으로 되돌아온다: `kubectl scale --replicas=10` → 몇 초 만에 4개
- 깨진 코드는 main에 못 들어간다: 직접 push → `GH006` 거부, 검사 실패 PR → merge 버튼 잠김 (#27)

**단점**
- merge 후 반영까지 최대 약 3분 걸린다 (실패 3에서 실제로 기다림)
- 새 image를 배포하려면 PR이 2번 필요하다: 코드 PR → CI가 image 게시 → `deployment.yaml`의 tag를 바꾸는 PR
- 확인할 곳이 많다: GitHub Actions, GHCR Packages, Argo CD 화면, `kubectl` 4곳

**한계**
- Secret(`secret.yaml`)은 Git에 없어서 Argo CD가 관리하지 않는다 → 새 클러스터에서는 손으로 만들어야 함
- ConfigMap이 바뀌어도 Pod는 자동으로 재시작되지 않는다 → `rollout restart`를 직접 해야 함 (실패 5)
- minikube는 node가 1개라 서버 고장, 여러 서버에 나누기는 테스트할 수 없었다
- tag를 바꾸는 PR은 아직 손으로 만든다 (CI가 PR까지 만들게 하는 건 하지 않음)

## 10. 느낀 점

- 403 에러의 원인은 log 마지막 줄 `write_package`에 그대로 써 있었다. 그 뒤로는 에러가 나면 log 마지막 줄부터 읽는다.
- PR이 초록✓여도 main에서 실패할 수 있었다. 지금은 merge 후 `gh run list --branch main`으로 main 실행까지 확인한다.
- `git push`를 해도 `paths`에 안 맞으면 image가 안 생겼다. 지금은 배포 전에 Packages에서 tag가 있는지 먼저 본다.
- Argo CD를 쓰고 나서 `kubectl`로 바꾼 값은 남지 않는다는 걸 직접 봤다 (10 → 4). 그래서 바꿀 것은 처음부터 파일을 고치고 PR을 올린다.
- 다시 한다면: 막힐 때마다 증상 · 명령 · 결과를 README에 바로 적고, 브랜치 이름(`ops/…`, `feature/…`)과 tag 규칙을 처음에 정하겠다.
