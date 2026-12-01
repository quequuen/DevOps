# 토이 프로젝트 — DevOps 수업 내용 기반

한 학기 동안 진행한 수업 실습을 그대로 토이 프로젝트로 제출합니다. 별도의 새 프로젝트를 만들지 않고, 지금까지 쌓아온 guestbook 애플리케이션과 그 배포 파이프라인 자체가 최종 결과물입니다.

## 최종 결과물

- [`guestbook/`](guestbook) → [`../guestbook/`](../guestbook) 심링크 — 애플리케이션 코드 원본
- [`k8s/`](k8s) → [`../week11/`](../week11) 심링크 — 지금 클러스터에 배포 중인 쿠버네티스 매니페스트 (ConfigMap, Secret 예시, Deployment, Service)
- [`argocd-application.yaml`](../argocd-application.yaml) — Argo CD가 위 매니페스트를 Git 기준으로 동기화하도록 등록한 Application

코드를 복사해두지 않고 심링크로 연결한 이유: 실제로 배포되고 있는 파일과 "제출용 사본"이 서로 달라질 위험이 없게 하기 위해서입니다 — GitOps 원칙("Git이 유일한 진실")을 제출 방식에도 그대로 적용했습니다.

## 지금 상태 (실제로 동작 중)

```bash
$ kubectl get application guestbook -n argocd
NAME        SYNC STATUS   HEALTH STATUS
guestbook   Synced        Healthy

$ kubectl get pods -l app=guestbook
guestbook-589cdff7f-nhm82   1/1   Running
guestbook-589cdff7f-w5qvp   1/1   Running
```

## 한 학기 파이프라인 요약

```
리눅스/쉘(2~3주) → Git 협업(3주) → Docker(5~7주) → Kubernetes(9~11주) → CI/GitHub Actions(12주) → CD/GitOps·Argo CD(13주)
```

각 단계의 상세 기록은 [`../README.md`](../README.md)의 주차별 정리를 참고하세요. 실습 중 겪은 실패와 해결 과정은 특히 [`week13/README.md`](../week13/README.md)에 자세히 남겨뒀습니다 (Argo CD의 Drift 자동 복구를 처음 겪은 경험 등).

발표 자료는 [`DevOps_프로젝트_발표.pptx`](DevOps_프로젝트_발표.pptx)로 같이 제출합니다.
