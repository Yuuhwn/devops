# 방명록 (DevOps) - 파이프라인 완주 기록

- GitHub: Yuuhwn / 저장소: https://github.com/Yuuhwn/devops
- 발표 자료: `project/DevOps_project.pdf`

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

### 그 밖에
- `connection refused 127.0.0.1:…` → Docker Desktop 실행 후 `minikube start`
- `deployment.yaml`의 `ghcr.io/내아이디/...` → `ghcr.io/yuuhwn/...` (ghcr.io는 소문자만)
- Actions 탭이 비어 있음 → PR이 만들어지지 않았음 → `build.yml`을 저장소 루트 `.github/workflows/`에 다시 작성 후 PR
- 푸시 직후 `gh pr checks`가 옛 결과 / `no checks reported` → 실행 등록 전이라 15초 기다린 후 확인
- Argo CD 설치 직후 `CreateContainerConfigError` → 설정이 만들어지기 전에 Pod가 먼저 떠서 생긴 일시적 상태, 1분 후 전부 Running

## 8. 느낀 점

- CI의 진짜 가치는 이미지를 만드는 것보다 **깨진 코드가 main에 못 들어오게 막는 것**. CI(검사)와 브랜치 보호(차단)가 함께 있어야 한다.
- 깃허브 액션은 화면 출력이 아니라 **종료 코드**(0 / 0 아님)만 본다.
- **Git이 곧 진실**: 손으로 replicas를 10으로 바꿔도 selfHeal이 4로 되돌렸다. 바꾸고 싶으면 PR로 남겨야 한다.
- 답은 대부분 이미 화면에 있었다. 로그는 아래에서 위로, Pod 문제는 `get → describe(Events) → logs`.
- 작은 서비스라면 compose가 더 합리적일 수 있다. 쿠버네티스와 Argo CD는 여러 서버, 여러 사람, 잦은 배포일 때 가치가 커진다.
- 다시 한다면: 막힐 때마다 증상과 명령을 바로 기록하고, 브랜치·태그 이름 규칙을 처음부터 정하겠다.
