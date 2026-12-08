# 실습 14. GitOps — Argo CD

내 git 저장소(Gitea)의 파일을 브라우저에서 고쳐 커밋하면 Argo CD 가 내 네임스페이스를 그 파일대로 맞춥니다 — 이것을 동기화(git 에 적힌 대로 클러스터에 apply)라고 부릅니다. 단계는 [HANDS_ON_4.md](../../HANDS_ON_4.md) 의 실습 14 · 15 ⑥ · 18 입니다. 아이디 · 비밀번호는 1:1 로 받는 `accounts.txt` 에 있습니다(Gitea · Argo CD 가 같음).

내 저장소의 `app/` 은 **헬름 차트**입니다. 템플릿(`templates/` · 값을 끼우는 YAML 파일)에 값 파일을 끼워 Argo CD 가 매니페스트(쿠버네티스 YAML)를 만들어 냅니다. 값 파일이 둘이라 같은 템플릿으로 두 환경이 나옵니다.

| 파일 | 하는 일 |
|---|---|
| `app/values-dev.yaml` | dev 의 값 — 버전(`tag`) · 파드 수 · 내 주소. Argo CD 의 내 앱 `-demo` 가 읽음. **실습 14 · 18 ① 에서 고치는 파일** |
| `app/values-prod.yaml` | prod 의 값 — 이름 `demo-prod` · 버전 · 파드 4개 · 카나리 켬 · 포트 · `prod.` 주소. 내 앱 `-prod` 가 읽음(수동 동기화 — SYNC 버튼을 눌러야 apply · 실습 15 ⑥ 에서 첫 동기화). **실습 18 에서 고치는 파일** |
| `app/values.yaml` | 모든 환경의 기본값 — 이미지 저장소 주소 · 기본 이름 · 포트 |
| `app/templates/deployment.yaml` | dev 쪽 템플릿(카나리를 안 켰을 때) — 디플로이먼트 · 롤링 |
| `app/templates/rollout.yaml` · `analysis.yaml` | prod 쪽 템플릿(카나리를 켰을 때) — Rollout(25% → 일시정지 → 50% → 30초 → 100%)과 AnalysisTemplate(백그라운드 분석 · 새 버전 파드가 다시 시작한 횟수) |
| `app/templates/service.yaml` · `ingress.yaml` | 서비스 · 인그레스 규칙. 이름 · 주소는 값에서 |
| `app/Chart.yaml` | 차트 이름 · 버전 |

이 폴더의 파일은 내 Gitea 저장소 `k8s-study-gitops` 의 `app/` 과 같은 내용 — **참고용 사본**입니다. 고치는 것은 브라우저의 Gitea 에서 합니다.
