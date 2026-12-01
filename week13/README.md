# Week 13 - GitOps (Argo CD)

- 유가이 아델 / 202444908

## 만든 것

- Argo CD v3.6 설치 (`argocd` 네임스페이스)
- 저장소 루트 `argocd-application.yaml` (PR #29로 Git에 기록)

```yaml
source:
  repoURL: https://github.com/Yuuhwn/devops.git
  targetRevision: main
  path: guestbook/k8s
destination:
  server: https://kubernetes.default.svc
  namespace: default
syncPolicy:
  automated:
    prune: true      # Git에서 지우면 삭제
    selfHeal: true   # 손으로 바꾸면 원복
```

- Application 파일은 `guestbook/k8s/` 바깥(루트)에 둠 → Argo CD가 자기 설정까지 관리하지 않도록
- `secret.yaml`은 Git에 없음 (`.example`만) → Argo CD가 관리하지 않고 클러스터에 직접 만든 Secret을 그대로 사용

## 1. 설치와 등록

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8443:443
kubectl apply -f argocd-application.yaml
```

| 애플리케이션 카드 | 리소스 트리 |
|---|---|
| ![](images/01-argocd-app-card.png) | ![](images/02-argocd-tree.png) |

![](images/03-get-application.png)

- `Healthy` + `Synced`, Auto sync is enabled
- 설치 직후 일부 Pod가 `CreateContainerConfigError` → 설정이 만들어지기 전에 먼저 떠서 생긴 일시적 상태, 1분 뒤 전부 Running

## 2. Git 변경 → 자동 반영 (replicas 2 → 4)

`deployment.yaml`의 `replicas: 4` PR(#30)을 머지만 함. `kubectl scale`은 입력하지 않음.

| Pod 4개 | Argo CD (`replicas 4 (#30)`) |
|---|---|
| ![](images/04-replicas-4-pods.png) | ![](images/05-replicas-4-argocd.png) |

- 처음엔 머지 후에도 Pod 2개 → Argo CD는 약 3분 간격으로 Git을 확인하기 때문
- `kubectl -n argocd annotate application guestbook argocd.argoproj.io/refresh=normal --overwrite`로 바로 반영

## 3. 손으로 변경 → selfHeal

```bash
kubectl scale deployment guestbook --replicas=10
```

| 터미널 | Argo CD |
|---|---|
| ![](images/06-selfheal-pods.png) | ![](images/07-selfheal-argocd.png) |

- 10개가 만들어지다가 곧바로 `Terminating` → Git에 적힌 4개로 복구
- Git에 없는 변경은 인정되지 않음 (drift → selfHeal). 바꾸고 싶으면 PR

## 4. 롤백 = git revert

```bash
git revert 2cb1963 --no-edit   # "replicas 4" 커밋
```

- PR 머지 → Argo CD가 다시 replicas 2로 맞춤
- `kubectl rollout undo`를 쓰면 selfHeal이 Git 상태로 다시 돌려놓음 → GitOps에서는 Git에서 되돌린다

## 5. 새 이미지 배포 (kubectl 없이)

1. 제목을 `{{ title }} CI/CD`로 바꾸는 PR 머지 → CI가 `ghcr.io/yuuhwn/guestbook:f18cef5` 게시
2. `deployment.yaml`의 `image:`를 `f18cef5`로 바꾸는 PR(#33, `배포: f18cef5`) 머지
3. Argo CD가 감지 → 새 ReplicaSet으로 롤링 업데이트

| Synced to `배포: f18cef5` | 새 ReplicaSet, 옛 Pod Terminating |
|---|---|
| ![](images/08-deploy-synced.png) | ![](images/09-deploy-rolling.png) |

![](images/10-browser-cicd.png)

- 제목 **방명록 (k8s) CI/CD**, 저장소 Redis
- 이미지를 GHCR에 푸시하는 것만으로는 배포되지 않음 → Git의 `image:`를 바꿔야 Argo CD가 "달라졌다"고 판단

## 6. 설정만 바꾸기 (PR #38)

- `configmap.yaml`: `APP_TITLE: "Yuuhwn의 방명록"` / `service.yaml`: `nodePort: 30081`
- PR 머지 → Argo CD Sync → ConfigMap이 새 값인지 확인 → `kubectl rollout restart deployment guestbook`
  (환경 변수는 Pod가 시작할 때만 읽기 때문에 재시작 필요)

| Argo CD (`설정 변경 … (#38)`) | nodePort 30081 |
|---|---|
| ![](images/15-argocd-settings-pr.png) | ![](images/14-nodeport-30081.png) |

![](images/13-browser-my-name.png)

- 처음엔 PR 머지 전에 재시작해서 옛 제목이 나옴 → 순서: Git → Sync → 확인 → 재시작
- `192.168.49.2:30081`은 노드 내부 주소라 Windows에서 열리지 않음 → `minikube service` 터널 `127.0.0.1:…`로 접속

## 정리

| | Push (CI가 직접 배포) | Pull (GitOps, Argo CD) |
|---|---|---|
| 클러스터를 바꾸는 주체 | 바깥 CI 서버 | 클러스터 안의 Argo CD |
| 바깥에 줄 권한 | 클러스터 접속 권한 필요 | 없음 |
| 배포 기록 | 파이프라인 로그 | Git 히스토리 |
| 되돌리기 | 파이프라인 재실행 | `git revert` |

- **Git이 곧 진실**: `kubectl scale --replicas=10` → 몇 초 뒤 Git에 적힌 4개로 돌아옴. 바꾸려면 파일 수정 + PR
- 사람이 하는 일은 코드 PR, 태그 PR 머지 = 배포 승인
