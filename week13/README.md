# 13주차 정리 (깃옵스) — Argo CD, 배포 전략, 모니터링

## 목표

- GitOps("Git이 곧 진실")의 개념과 기존(Push) 배포 방식과의 차이를 설명한다.
- Argo CD를 설치하고, Git 저장소와 클러스터를 실제로 동기화한다.
- Drift(클러스터가 Git과 달라지는 것)가 자동으로 복구되는 과정을 직접 관찰한다.
- 배포 전략(Recreate, Rolling, Blue/Green, Canary)과 A/B 테스트의 차이를 설명한다.
- 모니터링이 필요한 이유와 메트릭/로그/트레이스의 차이를 설명한다.

12주차 끝에 남겼던 고민("GHCR에 새 이미지가 올라온 것과 실제 배포는 별개다", "`kubectl set image`를 계속 손으로 입력해야 하나?")을 이번 주 Argo CD로 풀었다.

---

## 단어 정리

| 단어 | 뜻 |
|---|---|
| GitOps | Git + Operations: **Git으로 운영**한다 |
| Sync (동기화) | 클러스터 상태와 Git의 선언을 같게 맞추기 |
| Drift (표류) | 실제 상태가 Git의 선언에서 벗어난 것 |
| Prune (가지치기) | Git에서 지워진 리소스는 클러스터에서도 제거 |
| Self-heal (자가 치유) | 누가 손으로 바꿔도 Git 기준으로 되돌림 |

## Push 방식 vs Pull 방식(GitOps)

지금까지(12주차)는 "CI가 클러스터에 직접 명령"하는 Push 방식을 썼다면, GitOps는 **클러스터 안의 에이전트(Argo CD)가 Git을 지켜보다가 끌어간다(Pull)**.

| | Push (CI가 직접 배포) | Pull (GitOps, Argo CD) |
|---|---|---|
| 클러스터 수정 주체 | 바깥의 CI 서버 | 클러스터 안의 Argo CD |
| 필요한 권한 | CI에 클러스터 접속 권한을 줘야 함 | 바깥에 줄 권한이 없음 |
| 배포 기록 | 파이프라인 로그를 따로 관리 | Git 히스토리가 곧 배포 기록 |
| 누가 손으로 수정하면 | 별도의 감지/복구 체계 필요 | selfHeal이 감지하고 되돌림 |
| 되돌리기 | 이전 파이프라인 다시 실행 | `git revert` |

- Git(원하는 상태) vs 클러스터(현재 상태) — **Argo CD는 둘을 계속 비교하고 맞추는 감시자**다.

---

## Argo CD 설치 (minikube, 실제 수행)

```bash
$ kubectl create namespace argocd
namespace/argocd created
$ kubectl apply -n argocd --server-side --force-conflicts -f \
    https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
service/argocd-server serverside-applied
deployment.apps/argocd-server serverside-applied
statefulset.apps/argocd-application-controller serverside-applied
...
$ kubectl get pods -n argocd
NAME                                                READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                     1/1     Running   0          5m
argocd-applicationset-controller-56846db5fb-6z4z6   1/1     Running   0          5m
argocd-dex-server-5fd759dd9-xdsdm                   1/1     Running   0          5m
argocd-redis-86d4d669f7-sjzx4                        1/1     Running   0          5m
argocd-repo-server-966c64566-gr6sj                   1/1     Running   0          5m
argocd-server-677c666df4-gr4mx                       1/1     Running   0          5m
```

```bash
$ kubectl port-forward svc/argocd-server -n argocd 8443:443
Forwarding from 127.0.0.1:8443 -> 8080
$ kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
<초기 admin 비밀번호>   # https://localhost:8443 접속 시 사용, "안전하지 않음" 경고는 Argo CD의 자체 서명 인증서라서 정상
```

> `-n argocd`를 빠뜨리면 `default` 네임스페이스에 수십 개 오브젝트가 그대로 섞여 들어가 엉망이 된다 — 반드시 네임스페이스를 지정해서 적용해야 한다.

---

## 애플리케이션 등록

저장소 루트의 [`argocd-application.yaml`](../argocd-application.yaml) (※ `guestbook/`이나 `week13/` **안에 넣으면 안 됨** — Argo CD가 감시하는 경로 안에 자기 자신의 설정까지 들어가면 자기 자신을 관리 대상으로 삼아버린다):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/quequuen/DevOps.git
    targetRevision: main
    path: week11            # 현재 guestbook 매니페스트가 있는 경로
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true            # Git에서 지운 리소스는 클러스터에서도 삭제
      selfHeal: true          # 누가 손으로 바꾸면 Git 기준으로 되돌림
```

```bash
$ kubectl apply -f argocd-application.yaml
application.argoproj.io/guestbook created

$ kubectl get application guestbook -n argocd
NAME        SYNC STATUS   HEALTH STATUS
guestbook   Synced        Healthy
```

등록한 리소스 4개가 모두 Synced로 올라온 것을 `status.resources`로 확인:

```json
[{"kind":"ConfigMap","name":"guestbook-config","status":"Synced"},
 {"kind":"Service","name":"redis","status":"Synced"},
 {"kind":"Deployment","name":"guestbook","status":"Synced"},
 {"kind":"Deployment","name":"redis","status":"Synced"}]
```

> [참고] 이 repoURL은 11주차 실습 때 만든 `week11/` 경로를 그대로 가리킨다. 강의자료의 예시는 `guestbook/k8s/`로 모든 매니페스트를 한 곳에 모아 두는 구조인데, 이 저장소는 지금까지 주차별 폴더(`week09/`, `week11/`)에 매니페스트를 나눠 둔 상태라 구조가 다르다 — 아래 "고민거리"에 정리.

---

## 실습1 — Git 변경하기 (PR로 replicas 2→4, 실제 수행)

PDF가 시키는 대로 **kubectl이 아니라 PR로** 클러스터를 바꿔봤다.

```bash
$ git switch main && git pull --ff-only
$ git switch -c ops/scale-four
# week11/deployment.yaml의 replicas: 2 → 4로 수정
$ git add week11/deployment.yaml
$ git commit -m "ops: guestbook replicas 2→4 (실습1)"
$ git push -u origin ops/scale-four
$ gh pr create --fill          # PR #11
$ gh pr merge 11                # 사람이 직접 머지 (보호 규칙상 자동화 불가)
$ git switch main && git pull --ff-only
$ SCALE_COMMIT=$(git rev-parse HEAD)   # acb6628
```

머지 후 **아무도 `kubectl`을 입력하지 않았는데**, Argo CD가 기본 polling 주기(약 3분) 안에 새 커밋을 감지해서 자동으로 반영했다.

```bash
# 머지 직후 — 아직 이전 커밋을 보고 있음
$ kubectl get application guestbook -n argocd -o jsonpath='{.status.sync.revision}'
d3e519d8928a1efa5946508f13ee83f8ce0c58f8

# 약 3분 후 — 자동 재확인, 머지 커밋으로 갱신됨
$ kubectl get application guestbook -n argocd -o jsonpath='{.status.sync.revision}'
acb6628700a398d2593d21bbefbeea68afdec012

$ kubectl get pods -l app=guestbook
NAME                         READY   STATUS              RESTARTS   AGE
guestbook-68c4d4fdbf-5s5f6   0/1     ContainerCreating   0          0s
guestbook-68c4d4fdbf-6x7tq   1/1     Running             0          2d16h
guestbook-68c4d4fdbf-h2wbd   0/1     ContainerCreating   0          0s
guestbook-68c4d4fdbf-q9b6m   1/1     Running             0          2d16h

# 잠시 후 4개 모두 Running
$ kubectl get application guestbook -n argocd -o jsonpath='{.status.sync.status} {.status.health.status}'
Synced Healthy
```

- 확인한 것: **우리는 kubectl을 한 번도 입력하지 않았다.** `main`에 PR을 merge만 했을 뿐인데 클러스터가 바뀌었다 — 이것이 Push(12주차 CI)와 Pull(GitOps)의 가장 핵심적인 차이다.
- Sync 상태가 잠깐 `Progressing`으로 바뀌는 것도 관찰했다 (새 Pod가 뜨는 동안).

---

## Drift(표류) 자동 복구 — 실제로 겪은 사례

애플리케이션을 등록하기 전, 지난주 실습 중 `guestbook` replica 수를 4로 올려놓고 그대로 둔 상태였다 (Git의 `week11/deployment.yaml`에는 `replicas: 2`로 선언돼 있음). **Argo CD를 연결하자 등록한 지 몇 초 만에 자동으로 2개로 되돌렸다** — 손으로 아무것도 안 했다.

```bash
# 등록 직전
$ kubectl get deployment guestbook -o jsonpath='{.spec.replicas}'
4

# Application 등록 → automated.selfHeal 적용 직후
$ kubectl get pods -l app=guestbook
NAME                         READY   STATUS        RESTARTS   AGE
guestbook-68c4d4fdbf-4kfbc   1/1     Terminating   0          34h
guestbook-68c4d4fdbf-6x7tq   1/1     Running       0          34h
guestbook-68c4d4fdbf-q9b6m   1/1     Running       0          34h
guestbook-68c4d4fdbf-wgp89   1/1     Terminating   0          34h

$ kubectl get deployment guestbook -o jsonpath='{.spec.replicas}'
2
```

Git(원하는 상태) = `replicas: 2`, 클러스터(현재 상태) = `replicas: 4` → **OutOfSync** → `selfHeal`이 감지하고 맞춤 → 다시 **Synced**. 강의자료가 설명한 "드리프트 → 관찰 → 비교 → 조치"가 그대로 일어난 것을 직접 확인했다.

- 급하게 `kubectl scale`, `kubectl edit`으로 실험하고 원복을 깜빡하는 것이 실무에서 드리프트가 생기는 가장 흔한 이유라는 걸 몸으로 겪었다.

---

## 실습3 — 롤백 (`git revert`, 실제 수행)

실습1에서 올린 "replicas 2→4" 커밋을 **kubectl이 아니라 `git revert`로** 되돌렸다.

```bash
$ git switch main && git pull --ff-only
$ git switch -c ops/revert-scale
$ git revert 3cf17e4 --no-edit   # 실습1의 변경 커밋을 되돌림
$ git commit --amend -m "ops: guestbook replicas 4→2 복구 (실습3 - git revert)"
$ git push -u origin ops/revert-scale
$ gh pr create --fill   # PR #12
$ gh pr merge 12         # 사람이 직접 머지
```

머지(`3aaf3db`) 후, Argo CD가 다시 polling 주기 안에 감지해서 **스스로 Pod 2개를 Terminating시키고 2개로 되돌렸다**.

```bash
$ kubectl get pods -l app=guestbook
NAME                         READY   STATUS        RESTARTS   AGE
guestbook-68c4d4fdbf-5s5f6   1/1     Terminating   0          27h
guestbook-68c4d4fdbf-6x7tq   1/1     Running       0          3d19h
guestbook-68c4d4fdbf-h2wbd   1/1     Terminating   0          27h
guestbook-68c4d4fdbf-q9b6m   1/1     Running       0          3d19h

# 잠시 후
$ kubectl get pods -l app=guestbook
NAME                         READY   STATUS    RESTARTS   AGE
guestbook-68c4d4fdbf-6x7tq   1/1     Running   0          3d19h
guestbook-68c4d4fdbf-q9b6m   1/1     Running   0          3d19h

$ kubectl get deployment guestbook -o jsonpath='{.spec.replicas}'
2
$ kubectl get application guestbook -n argocd -o jsonpath='{.status.sync.status} {.status.health.status}'
Synced Healthy
```

- `kubectl rollout undo`와 달리, **되돌린 사실 자체가 커밋(`Revert "replicas 4"`)으로 Git에 남는다** — "누가, 언제, 왜 되돌렸는지"가 기록되고 PR로 리뷰도 받을 수 있다. 이 차이가 PDF가 강조한 `rollout undo` vs `git revert` 비교의 핵심이다.
- 만약 `kubectl rollout undo`로 되돌렸다면, selfHeal이 다시 Git 기준(`replicas: 4`, 그때는 아직 revert 전)으로 되돌려 버렸을 것이다 — GitOps에서는 클러스터를 직접 고치는 게 "고치는 것"이 아니라 오히려 자기 자신과 싸우는 꼴이 된다.

---

## 실습4 — prune (추가 → 확인 → 삭제 → 확인, 실제 수행)

"Git에서 지우면 클러스터에서도 지워지는가"를 직접 확인했다 — 양쪽 다 PR로만 작업했다.

**(1) 추가**

```bash
$ git switch main && git pull --ff-only && git switch -c ops/add-hello
$ cat > week11/hello.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: hello
data:
  MESSAGE: "GitOps"
EOF
$ git add week11/hello.yaml && git commit -m "ops: hello ConfigMap 추가 (실습4 - prune 전 단계)"
$ git push -u origin ops/add-hello && gh pr create --fill   # PR #13
$ gh pr merge 13   # 사람이 직접 머지
```

머지(`c374d22`) 후 Argo CD가 자동으로 생성:

```bash
$ kubectl get cm hello
NAME    DATA   AGE
hello   1      2s
$ kubectl get application guestbook -n argocd -o jsonpath='{.status.sync.status} {.status.health.status}'
Synced Healthy
```

**(2) 삭제**

```bash
$ git switch main && git pull --ff-only && git switch -c ops/remove-hello
$ git rm week11/hello.yaml && git commit -m "ops: hello ConfigMap 삭제 (실습4 - prune 확인)"
$ git push -u origin ops/remove-hello && gh pr create --fill   # PR #14
$ gh pr merge 14   # 사람이 직접 머지
```

머지(`f2dc9aa`) 후, `kubectl delete`를 한 번도 입력하지 않았는데도 클러스터에서 사라졌다:

```bash
$ kubectl get cm hello
Error from server (NotFound): configmaps "hello" not found
$ kubectl get application guestbook -n argocd -o jsonpath='{.status.sync.status} {.status.health.status}'
Synced Healthy
```

- `syncPolicy.automated.prune: true`가 없었다면, Git에서 파일을 지워도 Argo CD는 "새로 추가된 게 없으니" 그대로 두고 클러스터에는 `hello`가 계속 남아 있었을 것이다.
- 결론: **클러스터에서 무언가를 지우고 싶으면 `kubectl delete`가 아니라 Git에서 지우고 PR을 머지한다** — 그래야 "지운 사실"도 커밋 기록으로 남는다.

---

## 실습5 — 이미지 배포 (코드 수정 → CI 빌드 → Git 반영 → 롤아웃, 실제 수행)

CI(12주차)와 CD(이번 주)가 실제로 어떻게 이어지는지 처음부터 끝까지 직접 해봤다.

**(1) 코드 수정 → PR → 머지 → CI가 새 이미지 게시**

```bash
$ git switch main && git pull --ff-only && git switch -c feature/title-cicd
$ nano guestbook/templates/index.html
         # <h1>{{ title }}</h1> → <h1>{{ title }} · CI/CD</h1>
$ git commit -am "study: 제목에 CI/CD 표시 추가 (실습5 - 이미지 배포)"
$ git push -u origin feature/title-cicd && gh pr create --fill   # PR #15
$ gh pr merge 15   # 사람이 직접 머지
```

머지(`b9817b8`) 후 main에 대한 CI(12주차 워크플로)가 자동으로 돌아 새 이미지를 게시했다:

```bash
$ gh run list --branch main --limit 1
STATUS    CONCLUSION  TITLE                                              EVENT  HEAD SHA
completed success     Merge pull request #15 from quequuen/feature/title-cicd  push   b9817b8...
```

**(2) 이미지 태그 확인 → `deployment.yaml` 반영 → PR → 머지**

```bash
$ git switch main && git pull --ff-only
$ git rev-parse --short HEAD
b9817b8                                     # 이 커밋 해시가 곧 이미지 태그

$ git switch -c ops/image-b9817b8
$ nano week11/deployment.yaml
         # image: ghcr.io/quequuen/guestbook:v1 → ghcr.io/quequuen/guestbook:b9817b8
$ git diff
$ git commit -am "ops: 배포: b9817b8 (실습5 - 이미지 배포)"
$ git push -u origin ops/image-b9817b8 && gh pr create --fill   # PR #16
$ gh pr merge 16   # 사람이 직접 머지
```

**(3) Argo CD가 감지 → 롤링 업데이트**

머지(`70147ea`) 후, Argo CD가 polling 주기 안에 새 커밋을 감지해 **새 이미지로 롤링 업데이트**했다 (한동안 신/구 이미지 Pod가 함께 떠 있다가, 새 Pod가 Ready되면 옛 Pod가 내려간다):

```bash
$ kubectl get pods -l app=guestbook   # 전환 중
guestbook-589cdff7f-nhm82   1/1   Running   ghcr.io/quequuen/guestbook:b9817b8
guestbook-589cdff7f-w5qvp   1/1   Running   ghcr.io/quequuen/guestbook:b9817b8
guestbook-68c4d4fdbf-6x7tq   1/1   Running  ghcr.io/quequuen/guestbook:v1
guestbook-68c4d4fdbf-q9b6m   1/1   Running  ghcr.io/quequuen/guestbook:v1

# 전환 완료 후
$ kubectl get pods -l app=guestbook
guestbook-589cdff7f-nhm82   1/1   Running   ghcr.io/quequuen/guestbook:b9817b8
guestbook-589cdff7f-w5qvp   1/1   Running   ghcr.io/quequuen/guestbook:b9817b8

$ kubectl get application guestbook -n argocd -o jsonpath='{.status.sync.status} {.status.health.status}'
Synced Healthy
```

- 확인한 것: **우리는 `kubectl set image`를 한 번도 입력하지 않았다.** 12주차의 고민("이미지가 ghcr.io에 올라간 것만으로는 배포가 안 된다")이 여기서 완전히 풀렸다 — "이미지 게시"와 "Git의 `image:` 값 변경"은 서로 다른 단계이고, **후자(Git 반영)가 있어야만** Argo CD가 실제로 배포한다.
- 전체 흐름: 코드 PR 머지 → (CI) 이미지 빌드·게시 → 태그 확인 → `image:` 값 변경 PR → 머지 → (Argo CD) 롤링 업데이트. 두 번의 PR, 한 번도 사람이 클러스터에 직접 손대지 않았다.

---

## Argo CD 화면 읽는 방법

| 구분 | 값 | 의미 |
|---|---|---|
| Health | Healthy | 리소스가 정상 동작 (Pod Ready 등) |
| Health | Progressing | 바뀌는 중 (롤링 업데이트 진행) |
| Health | Degraded | 문제 있음 (ImagePullBackOff, CrashLoopBackOff 등) |
| Health | Missing | Git에는 있지만 클러스터에 아직 없음 |
| Sync | Synced | 클러스터 = Git |
| Sync | OutOfSync | 클러스터 ≠ Git (곧 맞추거나, 자동 동기화가 꺼져 있는 상태) |

- `Synced` + `Degraded`도 가능하다 — Git 내용 그대로 정확히 배포했는데, **그 Git 내용 자체가 틀린 경우**(예: 존재하지 않는 이미지 태그). 이때는 트러블슈팅 3단 루틴(`get → describe → logs`)으로 돌아가서 확인한다.
- CI → CD 연결은 자동이 아니다: ① CI가 새 이미지를 GHCR에 게시 → ② `deployment.yaml`의 `image:`를 그 태그로 바꾸는 PR을 사람이 머지 → ③ Argo CD가 바뀐 Git을 감지해 배포. **이미지를 푸시하는 것만으로 Git의 `image:`가 바뀌지는 않는다.**

---

## 배포 전략

| 전략 | 비유 | 방법 | 감당해야 할 것 |
|---|---|---|---|
| Recreate | 가게 문 닫고 인테리어 | 옛 Pod 전부 내리고 → 새 Pod | 그 사이 서비스 중단 |
| RollingUpdate (기본값) | 직원을 한 명씩 교대 | 새 Pod를 점진적으로 늘리고 기존 Pod를 점진적으로 줄임 | 잠깐 두 버전이 섞임 |
| Blue/Green | 옆에 새 매장 차리고 간판만 교체 | v2를 다 띄워 두고 → Service selector 한 줄로 한 번에 전환 | 두 환경 유지 비용 |
| Canary | 손님 10%만 새 메뉴로 | 일부에게만 v2 → 지켜본 후 → 늘리기 | 지켜볼 사람이 필요 |

- **Blue/Green 전환**은 실제로는 `kubectl patch svc guestbook -p '{"spec":{"selector":{"version":"green"}}}'`처럼 Service의 selector 한 줄만 바꾸는 것이다. 문제가 생기면 selector를 `blue`로 되돌리면 끝 — 옛 Pod가 그대로 살아있기 때문.
- **Canary**는 "새 버전이 안전한가?"를 에러율·응답시간으로 지켜보는 것이고, **A/B 테스트**는 배포 전략이 아니라 "어느 쪽이 더 좋은가?"(클릭률 등 비즈니스 지표)를 보는 실험이라는 점에서 질문 자체가 다르다.
- 정답은 없고 상황에 맞게 고른다: DB 구조가 바뀌어 두 버전이 같이 돌면 안 될 때는 Recreate, 평소의 작은 배포는 Rolling, 문제 생기면 즉시 통째로 되돌려야 할 때는 Blue/Green, 큰 변경을 일부에게 먼저 내보낼 때는 Canary.

## 모니터링 (개념 정리)

| 종류 | 형태 | 대표 도구 | 예 |
|---|---|---|---|
| Metric(메트릭) | 숫자 (시간에 따라) | Prometheus | CPU 80%, 요청 1200/초 |
| Logs(로그) | 텍스트 기록 | Loki, ELK | `ERROR: DB 연결 실패` |
| Traces(트레이스) | 요청의 여정 | Jaeger | "이 요청이 3초 걸린 이유" |

```
[앱/노드] ◀──메트릭 수집(주기적으로 찾아감)── [Prometheus] ──조회──▶ [Grafana] 시각화
```

- Prometheus: 주기적으로 찾아가서 숫자를 가져옴 / Grafana: 가져온 숫자를 대시보드로 보여줌 / Alertmanager: 임계값을 넘으면 알림.
- 메트릭은 "무엇이 이상한가?"를, 로그는 "왜 이상한가?"를 답해준다 — 그래서 둘 다 필요하다.
- "측정할 수 없으면 개선할 수 없다" — 이번 주는 `kubectl get application`으로 Sync/Health 상태만 숫자처럼 확인했고, Prometheus/Grafana 설치·대시보드 구성은 이번 실습에서는 직접 하지 않았다. 다음 과제로 남긴다.

---

## 트러블슈팅

| 증상 | 원인 | 확인 |
|---|---|---|
| `port-forward: unable to forward port ... Pending` | Argo CD Pod가 아직 준비 안 됨 | `kubectl get pods -n argocd -w`로 전부 `Running` 될 때까지 대기 (1~3분) |
| `https://localhost:8443`이 안전하지 않다는 경고 | Argo CD가 스스로 만든 인증서 (정상) | "고급 → localhost로 이동" |
| Argo CD 화면에 아무것도 안 뜸 | 레포가 private, 또는 `repoURL`/`path` 오타 | `gh repo view --json visibility`로 PUBLIC 확인, YAML 재확인 |
| "머지했는데 안 바뀌어요" | main에 머지 안 됨 / path 밖의 파일 / 아직 반영 전(기본 2~3분 간격) | `gh pr view`로 머지 확인, Argo CD 화면에서 Refresh/Sync 클릭 |

---

## 고민거리 (다음으로 이어짐)

- **매니페스트 경로 불일치**: 강의자료는 모든 쿠버네티스 매니페스트를 `guestbook/k8s/` 한 곳에 모아 두고 그 경로를 Argo CD가 지켜보는 구조를 전제로 한다. 이 저장소는 9~11주차 실습이 각각 `week09/`, `week11/` 폴더에 나뉘어 있어서(그리고 `week10/`은 별도 사정으로 손대지 않기로 함) 이번 실습에서는 일단 `week11/` 경로를 그대로 가리키게 등록했다. 다음에 `guestbook/k8s/`로 모으는 정리 PR을 한 번 올리고 Argo CD의 `path`를 그쪽으로 옮기는 게 깔끔할 것 같다.
- **Secret과 GitOps의 충돌**: 11주차에서 "비밀번호는 Git에서 분리"하기로 했는데(`secret.yaml`을 `.gitignore`), GitOps는 "Git에 없는 건 관리하지 않는다"가 원칙이라 Argo CD는 Secret을 전혀 모른다 — 그래서 Secret은 미리 손으로 `kubectl apply`해 둬야 하고, Git에서 지워도 Argo CD가 지우지 않는다. 실제 운영에서는 Sealed Secrets나 외부 비밀 관리 도구로 이 틈을 메운다고 한다.
- Prometheus/Grafana로 실제 CPU/메모리 그래프를 보는 것은 아직 안 해봤다 → 다음 실습 과제.

## 환경 정리

```bash
$ kubectl delete -f argocd-application.yaml
$ kubectl delete namespace argocd
$ minikube stop
```
