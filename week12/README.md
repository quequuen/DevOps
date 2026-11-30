# 12주차 정리 (깃허브 액션) — CI, 브랜치 보호

## 목표

- CI와 CD의 차이를 설명한다.
- workflow / trigger / job / step / runner 구조를 설명한다.
- 푸시(또는 PR) 시 자동으로 린트 → 테스트 → 빌드 → ghcr.io 푸시가 되는 워크플로를 직접 운영한다.
- 브랜치 보호 규칙으로, 검사를 통과하지 못한 코드가 main에 합쳐지는 것을 막는다.
- 빨간✗ → 초록✓이 실제로 무엨을 의미하는지 로그로 확인한다.

11주차 끝에 남겼던 고민("수정 → 빌드 → 푸시 → `kubectl set image`를 매번 손으로 반복하는 게 번거롭다", "문법 오류가 있는 코드가 main에 그대로 합쳐져도 아무도 막아주지 않는다")을 이번 주 CI와 브랜치 보호로 풀었다.

---

## CI / CD

| 개념 | 의미 |
|---|---|
| CI (Continuous Integration) | 코드를 합칠 때마다 자동으로 검사·테스트·빌드. 잘못된 코드가 main에 합쳐지는 것을 **검사만** 하고, 머지 차단은 브랜치 보호 규칙의 역할 |
| CD (Delivery) | 언제든 배포 가능한 상태 유지 (승인 단계 포함 가능) |
| CD (Deployment) | 검증을 통과한 변경을 운영까지 자동 반영 (다음 주 Argo CD) |

```
[코드 푸시] → [검사/테스트(실패 시 중단)] → [이미지 빌드] → [ghcr.io 푸시]  ← 이번 주 CI
                                                              ↓
                                              [쿠버네티스에 자동 배포]        ← 다음 주 CD
```

| 개념 | 의미 |
|---|---|
| workflow | `.github/workflows/*.yml` 파일 하나 |
| trigger (`on`) | 언제 실행할지 (push, pull_request, 수동 등) |
| job | 작업 단위. 각 job은 깨끗한 새 서버에서 시작 |
| step | job 안의 한 단계. `uses`(남의 액션) 또는 `run`(직접 명령) |
| runner (`runs-on`) | 실제로 돌아가는 서버 (`ubuntu-latest`는 깃허브가 빌려줌) |

각 step은 **종료 코드**로만 성공/실패를 판단한다 (0 = 초록✓, 그 외 = 빨간✗). 화면에 무엇이 찍히든 상관없다.

---

## 실습 1 — 워크플로 (`.github/workflows/build.yml`)

```yaml
name: Build and Push Image

on:
  push:
    branches: [main]
    paths:
      - 'guestbook/**'
      - '.github/workflows/build.yml'
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    defaults:
      run:
        working-directory: guestbook
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with: { python-version: '3.12' }
      - run: pip install ruff && ruff check . --select=E9,F          # 린트
      - run: python -m pip install -r requirements.txt && python -m unittest discover -s tests -v   # 테스트
      - uses: docker/login-action@v4   # PR이 아니고 main에 푸시됐을 때만
        if: github.event_name != 'pull_request' && github.ref == 'refs/heads/main'
        with: { registry: ghcr.io, username: ${{ github.actor }}, password: ${{ secrets.GITHUB_TOKEN }} }
      - uses: docker/metadata-action@v6   # 태그: 커밋 해시(7자리) + latest
        id: meta
        with:
          tags: |
            type=sha,prefix=,format=short
            type=raw,value=latest,enable={{is_default_branch}}
      - uses: docker/build-push-action@v7
        with:
          context: ./guestbook
          push: ${{ github.event_name != 'pull_request' && github.ref == 'refs/heads/main' }}
          tags: ${{ steps.meta.outputs.tags }}
```

- `GITHUB_TOKEN`은 깃허브가 실행마다 자동으로 발급하는 임시 토큰이라 시크릿을 따로 만들 필요가 없다.
- PR에서는 **이미지를 푸시하지 않는다** — 아직 main에 합쳐지지 않은 코드이므로 빌드만 해서 문제없는지 확인한다.
- `latest` 태그만 쓰면 어제의 `latest`와 오늘의 `latest`를 구분할 수 없어 롤백이 불가능해진다. 그래서 커밋 해시 태그를 같이 붙인다.

### 린트와 테스트의 차이

```python
print(APP_TITL)   # APP_TITLE의 오타
```

- 문법 검사: "이 파일이 파이썬으로 읽히는가" — 위 코드는 통과한다 (문법상 문제없음)
- 린트(`ruff --select=E9,F`): 실행하지 않고도 "정의 안 된 변수"를 잡아낸다 — 위 코드는 여기서 걸린다
- 테스트: 실제로 실행해서 의도한 동작을 하는지 확인 (`guestbook/tests/test_app.py`의 `test_health`, `test_add_and_read`)

로컬에서 CI와 같은 방식으로 먼저 확인:

```bash
$ cd guestbook
$ docker run --rm -v "$PWD":/app -w /app -e PYTHONDONTWRITEBYTECODE=1 python:3.12-slim \
    sh -c "pip install -q ruff -r requirements.txt && ruff check . --select=E9,F --no-cache \
           && python -m unittest discover -s tests -v"
All checks passed!
[INFO] REDIS_HOST 없음 → 메모리 모드로 동작합니다.
test_add_and_read (test_app.GuestbookTest.test_add_and_read) ... ok
test_health (test_app.GuestbookTest.test_health) ... ok

----------------------------------------------------------------------
Ran 2 tests in 0.031s

OK
```

---

## 실습 2 — 브랜치 보호, 빨간✗ → 초록✓

main에 문지기를 두기 위해 Rulesets로 보호 규칙을 걸었다. "검사 실패"와 "머지 차단"은 서로 다른 기능이라, 보호 규칙 없이는 검사가 실패해도 머지 버튼이 눌린다.

```bash
$ gh api "repos/quequuen/DevOps/rules/branches/main" --jq '.[].type'
deletion
non_fast_forward
pull_request
required_status_checks   # build 검사를 통과해야 머지 가능 — 이게 있어야 보호가 동작 중
```

### 실제로 겪은 빨간✗ → 초록✓

PR #8(11주차 작업 브랜치)을 열었을 때 `build` 체크 자체가 목록에 나타나지 않는 문제가 있었다 — 그 브랜치가 갈라져 나온 시점엔 워크플로 파일이 main에도, 그 브랜치에도 없었기 때문이다 (워크플로가 없으면 검사할 대상이 없으니 보호 규칙이 아예 평가를 못 함). main에 워크플로가 먼저 머지된 뒤, `git merge main`으로 워크플로 파일을 PR #8 브랜치에 가져오자 `pull_request: synchronize` 이벤트로 CI가 새로 돌았다.

```bash
$ gh run list --limit 4
completed  success  study: week11 ConfigMap/Secret/프로브 정리 ...   pull_request  1m18s
completed  success  study: week11 쿠버네티스 설정 분리와 상태 점검 ...  pull_request  1m12s
completed  success  Merge pull request #9 (week12 CI 추가)          push          1m17s
completed  success  study: week12 깃허브 액션 CI 워크플로 추가 ...    pull_request  1m6s
```

```bash
$ gh pr view 8 --json mergeStateStatus -q .mergeStateStatus
CLEAN   # BLOCKED(검사 누락) → CLEAN(검사 통과)으로 바뀐 것을 확인
```

- `ruff`나 테스트가 **진짜로** 실패했다면 Actions 탭에 빨간✗가 뜨고, 보호 규칙 덕분에 머지 버튼이 비활성화된다.
- 고치는 방법은 동일: 오타/버그를 수정한 커밋을 같은 브랜치에 푸시 → 자동으로 재검사 → 초록✓ → 머지 버튼 활성화.
- Actions 로그는 **맨 아래에서 위로** 읽으며 첫 번째 오류 줄(파일명·줄 번호)을 찾는다.

---

## FAQ / 트러블슈팅

| 증상 | 원인 | 확인 |
|---|---|---|
| Settings에서 `build` 검사가 검색되지 않음 | 워크플로가 그 브랜치에서 한 번도 실행된 적 없음 | PR을 올린 뒤 다시 확인, 또는 main과 병합해 워크플로 파일을 가져오기 |
| 머지 버튼이 계속 회색 | 검사가 아직 실행 중, 또는 승인 요구가 켜져 있음 | PR 아래 Checks 영역 확인, "Require approvals" 끄기(혼자 작업) |
| README만 고친 PR도 검사를 기다림 | `pull_request:` 트리거에 `paths` 필터가 없음(또는 있어도 전체 트리거) | 의도된 동작 — 보호 규칙은 PR 전체에 적용됨 |
| `git push`가 main에서 거부됨 | 보호 규칙이 정상 동작 중 | 브랜치 → PR로 올리기 |

---

## 고민거리 (다음 시간으로 이어짐)

- 지금은 `git push`로 main에 새 이미지가 ghcr.io까지 올라가는 것까지는 자동이지만, **그 이미지를 클러스터에 실제로 반영**하는 건 아직 사람이 `kubectl set image`로 직접 한다.
- GHCR에 새 이미지가 올라왔다는 사실만으로는 배포가 되지 않는다 — Git에 기록된 이미지 태그를 바꾸는 과정이 따로 필요해 보인다 → **Argo CD / GitOps**

## 환경 정리

```bash
$ gh run list --limit 1   # 마지막 실행 결과만 확인하고 넘어가기
```
