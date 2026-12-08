# 실습 가이드 — 쿠버네티스 스터디 4회차

1~3회차에 만든 내 네임스페이스 · 내 앱(demo)을 이제 git 으로 배포하고(GitOps), 새 버전을 일부 파드에만 먼저 내보내고(카나리 배포), 지킵니다(보안 기초). 마지막엔 커밋부터 카나리 분석까지 한 번에 이어 봅니다. 실습 번호는 14 · 15 · 17 · 18 입니다(16 은 3회차 종합 수리). 실습마다 일부러 망가뜨린 단계(고장 13 ~ 19)가 있습니다.

오늘부터 용어는 원래 이름으로 씁니다 — 1~3회차에 '칸' 이라 부른 것은 **네임스페이스**, '입구' 는 **인그레스**(요청을 받아 넘기는 프로그램은 Traefik), '접속 파일' 은 **kubeconfig 파일**입니다.

| 실습 | 폴더 | 하는 일 |
|---|---|---|
| 0. 준비 | — | 계정 파일 · 실습 파일 · 카나리 도구 받기, 3회차 끝 모습 확인, 브라우저 로그인 |
| 14. GitOps — Argo CD | `labs/14-gitops` | 손으로 만든 demo 치우기, 첫 동기화, git 으로 2.0, Revert, 고장 13 (Self Heal 이 되돌림) · 14 (없는 버전 — 롤링이 멈춤) |
| 15. 카나리 배포 — Argo Rollouts | `labs/15-canary` | 카나리 25% · promote, 고장 15 (멈춘 카나리), 단계 분석이 통과하면 자동 promote, Argo CD 로 같은 카나리 (prod 첫 동기화) |
| 17. 보안 기초 | `labs/17-security` | 내 권한 보기, 고장 16 (root 거부) · 17 (읽기 전용 파일시스템) · 18 (같은 네임스페이스만 받는 네트워크 정책 — Traefik 까지 막힘), Traefik 만 다시 열기 |
| 18. 종합 실습 | `labs/18-final` | dev → prod 승격, 25% 에서 분석이 보는 지표 보기, promote, 고장 19 (분석이 abort 한 카나리), git revert |

## 실습 0. 준비

폴더와 kubeconfig 파일은 앞 회차 그대로 씁니다. 새로 받는 것은 셋입니다 — 계정 파일 `accounts.txt`(사람마다 다름 · 1:1 로 받음 · 남에게 보내지 않음), 실습 파일 묶음 `labs4.zip`(누구나 같음 · 단체방), 카나리 도구(kubectl 의 argo rollouts 플러그인 · 아래 명령으로 받음).

### ① 계정 · 실습 파일 · 도구 받기

내 PC 에 맞는 쪽 하나만 합니다. 다시 쳐도 괜찮습니다.

**Windows** — PowerShell 에서 한 줄씩:

```powershell
cd $HOME\k8s-study
Move-Item "$HOME\Downloads\accounts.txt" . -Force
Expand-Archive "$HOME\Downloads\labs4.zip" . -Force       # 실습 14 · 15 · 17 · 18 파일 · HANDS_ON_4.md
$v = "https://github.com/argoproj/argo-rollouts/releases/download/v1.10.1"
curl.exe -L -o bin\kubectl-argo-rollouts.exe "$v/kubectl-argo-rollouts-windows-amd64"
$env:KUBECONFIG = "$HOME\k8s-study\kubeconfig"
kubectl argo rollouts version
Test-Path labs\17-security\secure.yaml
```

**Mac** — 터미널에서 한 줄씩 (첫 줄은 줄 끝의 `# 설명` 까지 붙여 넣어도 에러가 나지 않게 하는 설정):

```bash
setopt interactivecomments
cd ~/k8s-study
mv -f ~/Downloads/accounts.txt .
unzip -o ~/Downloads/labs4.zip -d .                   # 실습 14 · 15 · 17 · 18 파일 · HANDS_ON_4.md
brew install argoproj/tap/kubectl-argo-rollouts
export KUBECONFIG=~/k8s-study/kubeconfig
kubectl argo rollouts version
ls labs/17-security/secure.yaml
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts version
kubectl-argo-rollouts: v1.10.1+…
PS> Test-Path labs\17-security\secure.yaml
True
```

**확인** — 버전이 나오고 마지막 줄이 True(Mac 은 파일 이름)면 됩니다. 끝난 분은 accounts.txt 로 미리 로그인해 둡니다.

**막히면** — Windows: unknown command 면 새 PowerShell 창 · bin 폴더에 .exe 로 들어갔는지 · GitHub 이 막히면 단체방의 exe 를 bin 폴더에. Mac: zip 이 없고 labs4 폴더만 있으면 브라우저가 저절로 푼 것 — 그 안의 것을 k8s-study 에 끌어다 놓기.

실습 명령은 전부 **이 폴더(`k8s-study`) 맨 위**에서 칩니다. `labs` 안으로 더 들어가지 않습니다. 새 창 · 새 탭을 열면 `cd ~/k8s-study` 부터 칩니다.

### ② 3회차 끝 모습 확인

3회차 종합 수리의 shop 이 남았으면 지우고, demo · curl 과 카나리 도구를 확인합니다.

```powershell
cd ~/k8s-study                                      # 오늘 명령도 전부 이 폴더에서
kubectl delete -f labs/16-fix-it --ignore-not-found
kubectl get deploy,pods
kubectl argo rollouts version
```

나와야 할 화면 (예시)

```text
PS> kubectl get deploy,pods
deployment.apps/demo   3/3     3            3           6d      ← 3회차에 kubectl 로 만든 demo
pod/curl                    1/1     Running   0          20d
pod/demo-86bffd5566-h6hwr   1/1     Running   0          6d      (demo 셋)
PS> kubectl argo rollouts version
kubectl-argo-rollouts: v1.10.1+…
```

**확인** — demo 셋과 curl 이 보이고 도구 버전이 나오면 됩니다. demo 는 실습 14 ① 에서 지우고 git 으로 다시 만듭니다.

**막히면** — not found 는 괜찮음 · unknown command 면 ① 의 도구 받는 줄부터 · 'path does not exist' 면 cd ~/k8s-study.

### ③ 브라우저 탭 셋 · 로그인 확인

Gitea · Argo CD 에 로그인돼 있는지 봅니다(안 했으면 accounts.txt 로). Grafana 도 엽니다.

```powershell
cat accounts.txt                                    # 주소 · 아이디 · 비밀번호 (Gitea · Argo CD 가 같음)
# 브라우저 ①  http://git.54-116-91-235.sslip.io/       → 오른쪽 위 로그인
# 브라우저 ②  http://argocd.54-116-91-235.sslip.io/    → SIGN IN
# 브라우저 ③  http://grafana.54-116-91-235.sslip.io/   → 로그인 없음 (3회차와 같음)
```

나와야 할 화면 (예시)

```text
Gitea · 내 저장소 k8s-study-gitops → app/
Chart.yaml  values.yaml  values-dev.yaml  values-prod.yaml  templates/ (템플릿 다섯)
Argo CD · Applications
user1-demo   ♥ Healthy            OutOfSync(노란 화살표)   ← 손으로 만든 demo 가 git 과 다름
user1-prod   Missing(노란 유령)   OutOfSync(노란 화살표)   ← 아직 한 번도 동기화 안 함 (실습 15 ⑥ 에서)
```

**확인** — 내 앱 둘(-demo · -prod)만 보이면 됩니다. 남의 앱은 보이지 않고, 남의 저장소는 보이기만 하고 고쳐지지 않습니다.

**막히면** — 로그인이 안 되면 비밀번호를 복사할 때 앞뒤 공백 · Argo CD 목록이 비면 F5.

- 터미널은 Windows 는 **Windows Terminal + PowerShell**, Mac 은 기본 **터미널**입니다. 새 탭은 Windows `Ctrl+Shift+T`, Mac `Cmd+T`. 새 탭은 `cd ~/k8s-study` 부터 칩니다.
- 브라우저 주소(Gitea · Argo CD · Grafana)는 누구나 같습니다. Gitea · Argo CD 는 `accounts.txt` 의 같은 아이디 · 비밀번호로 로그인하고, Grafana 는 로그인이 없습니다.
- `# Gitea → …` · `# Argo CD → …` 처럼 `#` 으로 시작하는 줄은 치는 명령이 아니라 **브라우저에서 누를 곳**입니다.
- 명령은 **한 줄씩** 칩니다. 작은따옴표(`'`)는 그대로 둡니다.

**읽는 법** — 단계마다 **할 일 → 명령 → 나와야 할 화면 → 확인** 순서입니다. 나와야 할 화면은 예시라서 파드 이름 · 커밋 해시 · 숫자 · 시각은 사람마다 다릅니다. **(먼저 끝났으면)** 이 붙은 단계는 건너뛰어도 다음 단계에 지장이 없습니다.

---

## 실습 14. GitOps — Argo CD — `labs/14-gitops`

오늘부터 demo 는 kubectl 로 만들지 않습니다. 내 git 저장소(Gitea `k8s-study-gitops`)의 값 파일을 브라우저에서 고쳐 커밋하면 Argo CD 가 내 네임스페이스를 그 파일대로 맞춥니다. 이것을 **동기화**(git 에 적힌 대로 클러스터에 apply)라고 부릅니다. ① ~ ④ 는 **수동 동기화**(사람이 SYNC 버튼을 눌러야 apply)이고, ⑤ 에서 **자동 동기화**(git 이 바뀌면 Argo CD 가 저절로 apply)와 **Self Heal**(누가 kubectl 로 바꾼 것을 git 대로 되돌림)을 켭니다. 되돌릴 때는 **revert**(커밋을 거꾸로 하는 새 커밋)를 씁니다 — ⑥ 에서 Argo CD 의 **Rollback** 버튼(예전 동기화로 되돌림 · git 은 그대로)을 왜 쓰지 않는지 봅니다. Argo CD 화면에서 자주 보는 말: `Synced`(git 과 같음) · `OutOfSync`(git 과 다름) · `Healthy`(앱이 제대로 돎) · REFRESH(git 을 지금 다시 읽기 · apply 는 안 함) · 리소스 트리(앱이 만든 오브젝트를 나무 모양으로 그린 화면). 고치는 파일은 `app/values-dev.yaml` 하나이고, `labs/14-gitops` 폴더는 저장소와 같은 헬름 차트의 참고용 사본입니다(템플릿 = 값을 끼우는 YAML 파일). Argo CD 의 내 앱은 둘입니다 — `-demo`(dev · 이 실습) 와 `-prod`(prod · 실습 15 ⑥ 에서 처음 동기화 · 실습 18). 탭을 두 개 씁니다(① 지켜보기 · ② 명령).

### ① 손으로 만든 demo 치우기

오늘부터 demo 는 git 으로만 만듭니다. kubectl 로 만든 demo 를 지우고 Argo CD 를 봅니다.

```powershell
kubectl delete deploy,svc,ingress demo              # 3회차까지 손으로 만든 것 (curl 은 그대로)
kubectl get deploy
# Argo CD → Applications → 내 -demo 앱 카드
```

나와야 할 화면 (예시)

```text
PS> kubectl delete deploy,svc,ingress demo
deployment.apps "demo" deleted   service "demo" deleted   ingress … "demo" deleted
PS> kubectl get deploy
No resources found in k8s-study-user1 namespace.
Argo CD
user1-demo   Missing(노란 유령)   OutOfSync(노란 화살표)   ← git 에는 있는데 클러스터에는 없음
```

**확인** — 내 -demo 앱이 Missing(클러스터에 없음) · OutOfSync(git 과 다름)가 되면 됩니다. 브라우저의 내 주소도 지금은 404 입니다.

**막히면** — Missing 이 안 보이면 앱 카드의 REFRESH(git 을 지금 다시 읽기) · 남의 앱은 목록에 없습니다.

### ② 첫 동기화 — git 대로 만들기

Argo CD 에서 내 -demo 앱을 열어 SYNC → SYNCHRONIZE 를 누르고(git 대로 apply) kubectl 로 봅니다.

```powershell
# Argo CD → 내 -demo 앱 카드 → 위의 SYNC → 오른쪽 창의 SYNCHRONIZE
kubectl get deploy,svc,ingress demo                 # git 의 차트가 만든 그대로
```

나와야 할 화면 (예시)

```text
Argo CD
APP HEALTH ♥ Healthy     SYNC STATUS ✓ Synced to main (2bbafa1)
리소스 트리: user1-demo → deploy demo → rs → pod 2 · svc demo · ing demo
PS> kubectl get deploy,svc,ingress demo
deployment.apps/demo   2/2     2            2           1m       ← values-dev.yaml 의 replicaCount 2
```

**확인** — Synced(git 과 같음) · Healthy(앱이 제대로 돎)가 되고 demo 가 2/2 면 됩니다. Healthy 는 Argo CD 가 우리 readiness 를 읽은 결과입니다.

**막히면** — Progressing 이 오래면 파드가 뜨는 중(1분 안팎) · 리소스 트리에서 파드를 누르면 EVENTS · LOGS 탭.

### ③ git 으로 2.0 — 브라우저에서 커밋

탭 ① 에 지켜보기(첫 줄)를 켜고, Gitea 에서 버전 1.0 → 2.0 을 커밋한 뒤 Argo CD 에서 동기화합니다.

```powershell
kubectl exec -it curl -- sh -c 'while true; do curl -s -m1 demo/ | grep ver || echo FAIL; sleep 0.5; done'
# Gitea → k8s-study-gitops → app → values-dev.yaml → 연필(파일 수정)
# tag: "1.0" → "2.0" (따옴표는 그대로) → 맨 아래 '변경 내용을 커밋'
# Argo CD → REFRESH(git 다시 읽기) → DIFF(바뀐 줄 보기) → SYNC → SYNCHRONIZE
```

나와야 할 화면 (예시)

```text
Argo CD · DIFF
-  image: …/demo-app:1.0
+  image: …/demo-app:2.0          ← 바뀐 것은 이 한 줄
탭 ①
version  : 1.0  …  version  : 2.0     ← 섞였다가 2.0 만 · FAIL 없음
```

**확인** — 값 한 줄을 커밋했는데 이미지 줄이 바뀌어 2.0 이 되고 FAIL 이 없으면 됩니다. 템플릿(값을 끼우는 YAML 파일)에 3회차 실습 11 의 readiness · preStop 이 들어 있어서입니다.

**막히면** — 이미지가 …:2 면 따옴표가 빠진 것 · REFRESH 뒤에도 Synced 면 커밋이 안 된 것 · 안 눌러도 30초~1분 뒤 저절로 OutOfSync.

### ④ Revert — 되돌리기도 커밋으로

방금 커밋을 거꾸로 하는 새 커밋(Revert)을 만들고, SYNC 를 눌러 1.0 으로 돌아갑니다.

```powershell
# Gitea → 커밋 목록 → 방금 커밋 → 작업 ▾ → Revert → (창) Revert → 변경 내용을 커밋
# (메뉴를 못 찾으면 ③ 처럼 2.0 을 1.0 으로 다시 고쳐 커밋해도 같음)
# Argo CD → REFRESH → SYNC → SYNCHRONIZE
```

나와야 할 화면 (예시)

```text
Gitea · 커밋 목록
revert 3f9c2a1b7e                   ← 되돌리는 새 커밋 · 뒤는 ③ 커밋의 해시 (Revert 화면의 기본 제목)
app/values-dev.yaml 업데이트        ← ③ 의 커밋 (Gitea 가 붙인 기본 메시지)
탭 ①
version  : 2.0  …  version  : 1.0
```

**확인** — 탭 ① 이 1.0 이 되고 git 에 revert 커밋이 하나 더 남으면 됩니다 — 2회차 undo(클러스터만 이전으로)와 달리 git 도 1.0.

**막히면** — 커밋 목록 주소는 …/k8s-study-gitops/commits/branch/main · SYNC 뒤에도 2.0 이면 REFRESH 부터.

### ⑤ 고장 13 — 고쳐도 되돌아간다

자동 동기화(git 이 바뀌면 저절로 apply)와 Self Heal 을 켠 뒤, kubectl 로 demo 를 5개로 늘려 봅니다.

```powershell
# Argo CD → 내 -demo 앱 → DETAILS → SYNC POLICY → ENABLE AUTO-SYNC 체크 → OK → SELF HEAL 체크 → OK
kubectl scale deploy demo --replicas=5; kubectl get deploy demo -w     # 한 줄로 — 5 → 다시 2 · Ctrl+C
kubectl describe deploy demo                        # 맨 아래 Events 에 5 로 늘린 줄 · 2 로 줄인 줄
```

나와야 할 화면 (예시)

```text
PS> kubectl scale deploy demo --replicas=5; kubectl get deploy demo -w
deployment.apps/demo scaled
demo   2/5     2            2           20m
demo   2/2     2            2           20m      ← 1초 안팎에 되돌아감
PS> kubectl describe deploy demo
Normal  ScalingReplicaSet  25s  deployment-controller  Scaled up replica set demo-7b6f8d9c5 from 2 to 5
Normal  ScalingReplicaSet  23s  deployment-controller  Scaled down replica set demo-7b6f8d9c5 from 5 to 2
```

**확인** — 누가 되돌렸는지(Self Heal — kubectl 로 바꾼 것을 git 대로 되돌림)와, 5개가 필요하면 어디를 고치는지(git 의 values-dev.yaml · replicaCount) 말할 수 있으면 성공.

**막히면** — 2/2 만 보이면 이미 되돌아간 것(describe 의 Events 두 줄) · 되풀이하면 조금씩 늦어짐 · 끝내 안 돌아오면 Self Heal 이 꺼진 것.

### ⑥ 고장 14 — 없는 버전이 나갔다

자동 동기화가 켜진 채로 tag 를 아직 없는 "3.0" 으로 커밋하고, 무엇이 멈추고 무엇이 일하는지 봅니다.

```powershell
# Gitea → app/values-dev.yaml → tag: "1.0" → "3.0" → 커밋   (SYNC 는 안 누름 — 30초~1분 뒤 저절로)
kubectl get pods -l app=demo                        # 새 파드 하나만 못 뜸 · 이전 파드 둘은 그대로
# Argo CD → 내 -demo 앱 → HISTORY AND ROLLBACK → 위에서 둘째 줄(바로 전 배포)의 ⋮ → Rollback
#     → 창의 문구를 읽고 Cancel   (맨 윗줄은 지금 배포라 메뉴가 Redeploy)
# 고치기: Gitea 커밋 목록 → 방금 커밋 → Revert → 커밋   (30초~1분 뒤 저절로 1.0)
```

나와야 할 화면 (예시)

```text
PS> kubectl get pods -l app=demo
demo-5d8c9f7b4-k2x9p   0/1   ImagePullBackOff   0   40s     ← 3.0 은 없는 버전
demo-7b6f8d9c5-q4d62   1/1   Running            0   12m     (이전 버전 둘은 그대로 · 탭 ① FAIL 없음)
Argo CD
Degraded(빨간 깨진 하트) 60초 뒤   ✓ Synced   ← git 대로 맞췄는데 앱은 비정상
Rollback 창: Auto-Sync needs to be disabled in order for rollback to occur. …   → Cancel
```

**확인** — 자동으로 나갔지만 롤링이 멈춰 이전 버전이 계속 일했고, 고치는 길은 Revert 커밋(Rollback 버튼은 git 은 그대로 두고 자동 동기화까지 꺼야 함)이라고 말할 수 있으면 성공.

**막히면** — Rollback 창에서 OK 를 눌렀으면 ⑤ 처럼 자동 동기화(ENABLE AUTO-SYNC)를 다시 켜기 · 1분이 지나도 그대로면 REFRESH.

### 정리 — 쉬는 시간 전에

탭 ① 의 반복은 Ctrl+C 로 끕니다. demo 는 Argo CD 가 계속 맡은 채로 둡니다.

```powershell
kubectl get deploy,pods
```

나와야 할 화면 (예시)

```text
PS> kubectl get deploy,pods
deployment.apps/demo   2/2     2            2           25m      ← git 의 replicaCount 2 · 버전은 Revert 대로 1.0
pod/curl                    1/1     Running   0          20d
pod/demo-7b6f8d9c5-q4d62    1/1     Running   0          13m      (demo 둘)
```

**확인** — demo 2/2 와 curl 만 있으면 됩니다. 이제 demo 를 kubectl 로 고치면 Self Heal 이 git 대로 되돌립니다.

---

## 실습 15. 카나리 배포 — Argo Rollouts — `labs/15-canary`

**카나리 배포**는 새 버전을 일부 파드에만 먼저 내보내고, 보고 나서 나머지를 바꾸는 방법입니다. 디플로이먼트 대신 **Rollout**(디플로이먼트 자리에 쓰는 Argo Rollouts 의 오브젝트 · 카나리 단계를 적을 수 있음)으로 파드 4개 중 1개만 먼저 바꿉니다. 단계 사이에서 Rollout 이 **일시정지**(pause)하면 사람이 **promote**(다음 단계로 넘기기)하거나 **abort**(카나리를 중단하고 새 버전 파드를 0 으로 · 이전 버전만 남김)합니다. ⑤ 는 사람 대신 **분석**(Prometheus 에 지표를 물어 통과 · 실패를 정하는 기능)을 씁니다 — 카나리 단계 사이에 끼워 넣은 **단계 분석**이 새 버전 파드의 다시 시작 수를 15초마다 세 번 묻고, 모두 0 이라 통과하면 자동으로 promote 됩니다. 무엇을 · 몇 초마다 · 어떤 값이면 통과인지는 AnalysisTemplate 에 적고, 분석 한 번의 실행 기록은 AnalysisRun 에 남습니다. ① ~ ⑤ 의 명령은 `kubectl argo rollouts …` 입니다. 마지막 ⑥ 은 같은 카나리를 이번엔 Argo CD 로 — 먼저 ① ~ ⑤ 의 canary 를 지워 파드 자리를 비우고, 내 `-prod` 앱을 처음 동기화해서 Rollout `demo-prod` 4개를 띄웁니다. 이 prod 는 지우지 않고 실습 18 에서 이어 씁니다. 탭을 두 개 씁니다(① 지켜보기 · ② 명령).

### ① 카나리 띄우기

탭 ② 에서 Rollout canary 1.0 × 4 를 띄우고(윗 두 줄), 탭 ① 에서 마지막 줄로 지켜봅니다.

```powershell
kubectl apply -f labs/15-canary/rollout.yaml        # 탭 ②
kubectl argo rollouts get rollout canary            # 탭 ② · Healthy 가 될 때까지 몇 번
kubectl exec -it curl -- sh -c 'while true; do curl -s -m1 canary/ | grep ver || echo FAIL; sleep 0.5; done'
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts get rollout canary
Status:          ✔ Healthy          Step: 4/4     SetWeight: 100
NAME                                KIND        STATUS     AGE    INFO
└──# revision:1
   └──⧉ canary-59699447d9           ReplicaSet  ✔ Healthy  105s   stable
      ├──□ canary-59699447d9-2sh78  Pod         ✔ Running  105s   ready:1/1    (파드 넷)
```

**확인** — Status 가 Healthy 이고 탭 ① 에 version : 1.0 이 흐르면 됩니다. Rollout 은 디플로이먼트 자리에 쓰는 오브젝트로, 카나리 단계를 적을 수 있습니다.

**막히면** — Progressing 이면 파드가 뜨는 중 · 탭 ① 에 반복이 돌면 Ctrl+C 먼저 · FAIL 은 서비스 canary 에 아직 파드가 없어서.

### ② 25% 만 새 버전으로

rollout.yaml 의 1.0 을 2.0 으로 고쳐 apply 하고, 4개 중 1개만 2.0 인 채 일시정지한 것을 봅니다.

```powershell
kubectl apply -f labs/15-canary/rollout.yaml            # 1.0 → 2.0 고친 뒤
kubectl argo rollouts get rollout canary
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts get rollout canary
Status:          ॥ Paused          Message: CanaryPauseStep
Step:            1/4     SetWeight: 25     ActualWeight: 25     Updated: 1 · Current: 4
├──# revision:2   ⧉ canary-6ff9dfbcd8   ✔ Healthy   canary    ← 2.0 × 1
└──# revision:1   ⧉ canary-59699447d9   ✔ Healthy   stable    ← 1.0 × 3
탭 ①
version : 1.0 · 1.0 · 1.0 · 2.0 …     ← 넷에 하나꼴로 2.0 · FAIL 없음
```

**확인** — Paused · Step 1/4(첫 단계를 마치고 일시정지) · 2.0 하나 · 1.0 셋(모두 4개)이면 됩니다. 일시정지한 동안 새 버전을 보고 promote(다음 단계로 넘기기)할지 정합니다.

**막히면** — apply 가 unchanged 면 파일을 저장 안 한 것 → 저장하고 다시 apply · Progressing 이 길면 새 파드가 뜨는 중.

### ③ promote — 다음 단계로

promote 하면 50% → 30초 → 100% 로 저절로 갑니다. 끝까지 지켜봅니다.

```powershell
kubectl argo rollouts promote canary
kubectl argo rollouts get rollout canary --watch    # Healthy 까지 · Ctrl+C
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts promote canary
rollout 'canary' promoted
Step: 2/4 (SetWeight 50) → 3/4 (30초) → 4/4      ← 앞의 2 · 3 · 4 = 마친 단계 수
Status:          ✔ Healthy      ← 2.0 × 4 가 이제 stable
```

**확인** — Healthy 가 되고 탭 ① 이 2.0 만이면 됩니다.

### ④ 고장 15 — 멈춘 카나리

2회차 고장 8 의 새 버전을 카나리로 내보내고, 60초 뒤 상태를 보고 abort(새 버전 파드를 0 으로)합니다.

```powershell
kubectl apply -f labs/15-canary/rollout-broken.yaml
kubectl argo rollouts get rollout canary            # 60초 뒤 다시
kubectl argo rollouts abort canary
kubectl apply -f labs/15-canary/rollout.yaml        # ② 에서 2.0 으로 고쳐 둔 파일 → Healthy
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts get rollout canary
Status:   ✖ Degraded     Step: 0/4     SetWeight: 25     ActualWeight: 0
Message:  ProgressDeadlineExceeded: ReplicaSet "canary-656b7c6678" has timed out progressing.
├──# revision:3   ⧉ canary-656b7c6678   ◌ Progressing   canary   ← 2.0+9090 · ready:0/1
├──# revision:2   ⧉ canary-6ff9dfbcd8   ✔ Healthy       stable   ← 2.0 × 3
탭 ①  version : 2.0 만 · FAIL 없음
```

**확인** — 새 버전 파드가 준비되지 않아 25% 로 가는 첫 단계에서 멈추고(실제 0%), 60초 뒤 Degraded(기한 안에 못 됨), 그동안 이전 버전(2.0 셋)만 일했다고 말할 수 있으면 성공.

**막히면** — 원인은 새 버전 파드의 describe(Readiness probe failed) · abort 뒤에도 Degraded 인 건 마지막 줄 apply 로 풂.

### ⑤ 단계 분석으로 자동 promote

AnalysisTemplate 과 단계 분석을 넣은 Rollout(1.0)을 apply 하고, promote 없이 지켜봅니다.

```powershell
kubectl apply -f labs/15-canary/analysis.yaml       # AnalysisTemplate — 무엇을 · 몇 초마다 · 통과 기준
kubectl apply -f labs/15-canary/rollout-auto.yaml   # 25% → 단계 분석(통과해야 다음) → 50% → 20초 → 100%
kubectl argo rollouts get rollout canary --watch    # Healthy 까지 · Ctrl+C
kubectl get analysisrun
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts get rollout canary --watch
Step: 1/4   SetWeight: 25     ← 단계 분석 중 (Prometheus 에 15초마다 세 번 물음)
│  └──α canary-59699447d9-5-1  AnalysisRun   ✔ Successful   45s   ✔ 3
Status:          ✔ Healthy   Step: 4/4   SetWeight: 100     ← promote 를 안 눌렀는데 끝까지
PS> kubectl get analysisrun
NAME                     STATUS       AGE
canary-59699447d9-5-1    Successful   1m
```

**확인** — promote 없이 Healthy 까지 가고 AnalysisRun(분석 한 번의 실행 기록)이 Successful(측정 세 번 ✔)이면 됩니다. 분석이 통과해서(새 버전 다시 시작 수 0) 사람 대신 자동으로 promote 됐습니다.

**막히면** — AnalysisRun 이 Error 면 kubectl describe analysisrun 의 Message(주소 · 쿼리) · 1.0 이 이미 stable 이면 단계 없이 끝남.

### ⑥ Argo CD 로 같은 카나리

탭 ① 은 Ctrl+C 로 끄고 canary 를 지운 뒤, 내 -prod 앱을 동기화해 Rollout demo-prod 4개를 봅니다.

```powershell
kubectl delete -f labs/15-canary/rollout-auto.yaml -f labs/15-canary/analysis.yaml --ignore-not-found
# Argo CD → 내 -prod 앱 → SYNC → SYNCHRONIZE → 리소스 트리
kubectl argo rollouts get rollout demo-prod          # Healthy · 1.0 × 4 가 될 때까지 몇 번
kubectl get ingress demo-prod                        # HOSTS 의 prod 주소를 브라우저에
```

나와야 할 화면 (예시)

```text
rollout… "canary" deleted   service "canary" deleted   analysistemplate… "canary-restarts" deleted
Argo CD
user1-prod   ♥ Healthy   ✓ Synced     리소스 트리: rollout demo-prod · analysistemplate · svc · ing
PS> kubectl argo rollouts get rollout demo-prod
Status:          ✔ Healthy          Step: 4/4     SetWeight: 100     ← 1.0 파드 넷
PS> kubectl get ingress demo-prod
demo-prod   traefik   prod.user1.54-116-91-235.sslip.io   …   80   1m
```

**확인** — canary 는 지워지고, 같은 차트 · 다른 값 파일로 prod 는 Rollout 1.0 × 4 · prod 주소에 version : 1.0 이면 됩니다. 카나리 단계는 종합 실습에서 버전을 커밋할 때 봅니다.

**막히면** — 처음 뜨는 Rollout 은 단계 없이 바로 100% · 파드 넷이 뜨는 데 1분 안팎 · Pending 이면 kubectl get pods 에 canary 가 남았는지.

### ⑦ 대시보드 (먼저 끝났으면)

같은 도구로 브라우저 화면을 엽니다. 단계 막대와 Promote · Abort 버튼이 있습니다.

```powershell
kubectl argo rollouts dashboard                     # 끌 때 Ctrl+C
# 브라우저  http://localhost:3100/rollouts → 위 NAMESPACE 입력란에 내 네임스페이스 이름 → demo-prod
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts dashboard
INFO[0000] Argo Rollouts Dashboard is now available at http://127.0.0.1:3100/rollouts
```

**확인** — 내 네임스페이스의 demo-prod 가 단계 막대와 같이 보이면 됩니다. 버튼은 누르지 않습니다(prod 는 종합 실습에서) · 내 PC 에서만 열리는 화면.

### 정리 — 쉬는 시간 전에

탭 ① 반복 · ⑦ 대시보드가 아직 돌면 Ctrl+C 로 끄고 남은 파드를 봅니다. 지우는 것은 없습니다.

```powershell
kubectl get pods
```

나와야 할 화면 (예시)

```text
PS> kubectl get pods
curl                    1/1     Running   0          20d
demo-7b6f8d9c5-q4d62    1/1     Running   0          40m       ← Argo CD 가 띄운 dev (demo 둘)
demo-prod-5c588657f6-…  1/1     Running   0          3m        ← ⑥ 의 prod (넷 · 종합 실습에서 이어 씀)
```

**확인** — curl 1개 · demo 2개 · demo-prod 4개(둘 다 Argo CD 가 띄운 것)만 있고 canary 가 없으면 됩니다.

---

## 실습 17. 보안 기초 — 권한 · root · 정책 — `labs/17-security`

내 kubeconfig 파일이 누구이고 무엇을 해도 되는지 묻고(**RBAC** — 누가 · 무엇을 · 어느 네임스페이스에서 할 수 있나를 적는 권한 규칙), root 로 도는 demo 를 root 없이 · 파일시스템에 못 쓰게 바꾸고(securityContext), 다른 네임스페이스에서 내 앱으로 못 들어오게 막습니다(**네트워크 정책** — 파드로 들어오고 나가는 연결을 고르는 규칙 · NetworkPolicy). kubeconfig 파일의 '나' 는 사람이 아니라 네임스페이스의 **ServiceAccount**(파드 · 프로그램이 쓰는 계정)입니다. 네임스페이스마다 **Pod Security**(네임스페이스에 라벨 한 줄로 파드 스펙을 검사)가 restricted 기준으로 경고만 하게 걸려 있어서, apply 할 때 Warning 이 나와도 막지는 않습니다. ② ③ 의 파일 다섯은 같은 디플로이먼트 `secure` 를 한 줄씩 더해 가며 고친 것이라 차례대로 apply 합니다(apply 할 때마다 이전 파드를 먼저 내려서 파드는 늘 하나만 보입니다). ③ 의 **emptyDir** 은 파드와 같이 생겼다 사라지는 빈 디렉터리입니다. ④ 는 순서가 다릅니다 — 다 같이 host 네임스페이스 demo 를 먼저 불러 보고, host 네임스페이스에 정책이 걸린 뒤 다시 불러 봅니다. 정책에 막히면 거절이 아니라 응답 없음(타임아웃)입니다.

### ① 내 권한 보기

kubeconfig 의 '나' 가 누구이고 무엇을 해도 되는지 묻고, 막힌 문구를 끝까지 읽습니다.

```powershell
kubectl auth whoami
kubectl auth can-i create deployments               # 내 네임스페이스에 디플로이먼트 만들기
kubectl auth can-i get pods -n k8s-study-host        # 옆(host) 네임스페이스 보기
kubectl auth can-i get secrets                      # 내 네임스페이스의 시크릿 읽기
kubectl get rolebindings                            # 권한을 누구에게 줬는지(RoleBinding) 보기
```

나와야 할 화면 (예시)

```text
PS> kubectl auth whoami
Username    system:serviceaccount:k8s-study-user1:participant     ← 사람이 아니라 ServiceAccount
can-i  →  yes  /  no  /  yes                ← 내 것은 되고 · 옆 네임스페이스는 안 되고 · 시크릿은 읽힘
PS> kubectl get rolebindings
Error from server (Forbidden): rolebindings.rbac.authorization.k8s.io is forbidden:
User "system:serviceaccount:k8s-study-user1:participant" cannot list resource "rolebindings"
in API group "rbac.authorization.k8s.io" in the namespace "k8s-study-user1"
```

**확인** — Forbidden 의 누가(User) · 동사(list) · 자원(rolebindings) · API 그룹 · 네임스페이스를 짚으면 성공.

**막히면** — whoami 가 없는 명령이면 kubectl 이 오래된 것 — kubectl version 이 1.28 이상이어야 함.

### ② 고장 16 — root 로 돌지 마라

root 로 도는 demo 를 띄워 경고와 UID 를 보고, root 금지 · UID 1000 을 차례로 더합니다.

```powershell
kubectl apply -f labs/17-security/root.yaml          # Warning 줄을 읽기
kubectl rollout status deploy/secure; kubectl exec deploy/secure -- id
kubectl apply -f labs/17-security/nonroot-only.yaml  # root 금지 한 줄만
kubectl get pods -l app=secure                      # 왜 못 뜨나 → 다음 줄
kubectl describe pods -l app=secure                 # 맨 아래 Events
kubectl apply -f labs/17-security/nonroot.yaml       # + UID 1000
kubectl rollout status deploy/secure; kubectl exec deploy/secure -- id
```

나와야 할 화면 (예시)

```text
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (…), …
uid=0(root) gid=0(root) groups=0(root)                ← 우리 이미지는 root 로 돈다
secure-6c9d7f8b4-k2mvc   0/1   CreateContainerConfigError   0   16s
Events:  Error: container has runAsNonRoot and image will run as root
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),…   ← root 아님 · 앱도 정상
```

**확인** — root 금지만 적으면 kubelet 이 띄우지 않고(고장 16), UID 까지 적으면 uid=1000 으로 돕니다.

**막히면** — Warning 은 Pod Security 가 알려만 주는 것(만들어짐) · secure.yaml 전까지 apply 할 때마다 나옴(항목이 넷 → 셋).

### ③ 고장 17 — 읽기 전용 파일시스템

읽기 전용 파일시스템에서 앱이 죽는 까닭을 로그에서 찾고, /tmp 만 열어 다 갖춘 모양으로 고칩니다.

```powershell
kubectl apply -f labs/17-security/readonly.yaml      # + 읽기 전용 파일시스템
kubectl get pods -l app=secure                      # Error · RESTARTS 가 는다
kubectl logs deploy/secure --previous --tail=20      # 죽기 전 로그의 Caused by 줄
kubectl apply -f labs/17-security/secure.yaml        # + /tmp emptyDir · restricted 줄 → Warning 없음
kubectl rollout status deploy/secure; kubectl exec deploy/secure -- touch /x
```

나와야 할 화면 (예시)

```text
secure-966b6b4cb-5jgrp   0/1   Error   2 (38s ago)   46s
Caused by: …WebServerException: Unable to create tempDir. java.io.tmpdir is set to /tmp
Caused by: java.nio.file.FileSystemException: /tmp/tomcat.8080.…: Read-only file system
deployment.apps/secure configured                  ← Warning 줄이 없다 = restricted 통과
touch: cannot touch '/x': Read-only file system     ← 앱은 도는데 파일시스템엔 못 씀
```

**확인** — 읽기 전용이면 Tomcat 이 /tmp 를 못 써서 죽고(고장 17), /tmp 자리에 emptyDir(파드와 같이 생겼다 사라지는 빈 디렉터리)을 붙이면 경고 없이 도는 것을 보면 됩니다.

**막히면** — Terminating 만 보이거나 previous 가 없다면 몇 초 뒤 다시 · 마지막 줄의 exit code 1 은 맞는 결과(쓰기 실패).

### ④ 고장 18 — 같은 네임스페이스만

host 네임스페이스 demo 를 먼저 부르고, 내 네임스페이스에 정책을 건 뒤 세 곳에서 다시 부릅니다.

```powershell
kubectl exec curl -- curl -s -m 3 demo.k8s-study-host/     # host 네임스페이스 demo — 정책 전에 먼저
kubectl apply -f labs/17-security/same-ns-only.yaml
kubectl exec curl -- curl -s -m 3 demo/                    # 내 네임스페이스 → 내 demo
kubectl exec curl -- curl -s -m 3 demo.k8s-study-host/     # host 네임스페이스도 걸었으면 → 응답 없음
# 브라우저에서 내 주소 새로 고침 (Traefik 은 traefik 네임스페이스)
```

나와야 할 화면 (예시)

```text
(정책 전)  version  : 1.0      ← 옆 네임스페이스 demo 도 그냥 불린다 — 기본은 다 열림
(내 네임스페이스)    version  : 1.0      ← 같은 네임스페이스는 됨
(정책 뒤)  command terminated with exit code 28     ← 3초 동안 응답 없음(타임아웃)
브라우저:  30초쯤 돌다가 Gateway Timeout             ← Traefik 도 다른 네임스페이스라 막힘 (기다리지 말고 ⑤ 로)
```

**확인** — 네트워크 정책(파드로 들어오는 연결을 고르는 규칙)을 건 네임스페이스에는 같은 네임스페이스 파드만 닿고, 옆 네임스페이스 · Traefik 에서 오는 것은 응답 없이 막히는 것(고장 18)을 보면 됩니다.

**막히면** — 첫 줄부터 응답이 없으면 host 쪽에 이미 정책(그대로 진행) · 그 뒤에도 열리면 아직 안 건 것 · 내 demo 도 막히면 podSelector.

### ⑤ Traefik 만 다시 열기

traefik 네임스페이스에서 8080 으로 오는 것을 더 허용하고, 브라우저와 옆 네임스페이스를 다시 봅니다.

```powershell
kubectl apply -f labs/17-security/allow-traefik.yaml
kubectl get networkpolicy
# 브라우저에서 내 주소 새로 고침 → 다시 열림
kubectl exec curl -- curl -s -m 3 demo.k8s-study-host/     # 옆 네임스페이스는 여전히
```

나와야 할 화면 (예시)

```text
PS> kubectl get networkpolicy
NAME            POD-SELECTOR   AGE
allow-traefik   <none>         5s
same-ns-only    <none>         3m
브라우저:  version : 1.0 · pod : demo-…      ← traefik 네임스페이스만 더 허용
command terminated with exit code 28          ← 옆 네임스페이스 curl 은 그대로 막힘
```

**확인** — 정책은 더해집니다 — '같은 네임스페이스, 또는 traefik 네임스페이스에서 8080'. 브라우저는 열리고 옆 네임스페이스는 막혀 있으면 됩니다.

**막히면** — 브라우저가 그대로면 몇 초 뒤 다시 · 내 주소는 kubectl get ingress 의 HOSTS.

### 정리 — 종합 실습 전에

secure 와 네트워크 정책 둘을 지우고, 브라우저에 Gitea · Argo CD · Grafana 탭 셋을 열어 둡니다.

```powershell
kubectl delete deploy secure
kubectl delete networkpolicy same-ns-only allow-traefik
kubectl get deploy,networkpolicy
```

나와야 할 화면 (예시)

```text
PS> kubectl get deploy,networkpolicy
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/demo   2/2     2            2           1h      ← Argo CD 가 맡은 dev 만 · 정책 없음
```

**확인** — demo 2/2 만 남고 정책이 없으면 됩니다(demo-prod 는 Rollout 이라 이 목록엔 없음). 현업이면 정책은 남겨 두는 쪽입니다.

---

## 실습 18. 종합 실습 — 커밋부터 분석까지 — `labs/18-final`

커밋 한 줄이 dev 를 거쳐 prod 까지 가는 길을 한 번에 이어 봅니다. 바꾸는 건 Gitea 의 값 파일 둘(`values-dev.yaml` · `values-prod.yaml`)뿐이고 명령은 보기와 promote 한 번뿐입니다. prod 는 실습 15 ⑥ 에서 이미 동기화해 두었으니 Rollout `demo-prod` 1.0 × 4 로 떠 있습니다(아직이면 Argo CD 에서 내 `-prod` 앱의 SYNC 버튼부터). dev 는 커밋만 하면 저절로 바뀝니다(자동 동기화). prod 는 dev 에서 확인한 버전을 prod 값 파일로 올리는 커밋(**승격**) 뒤, SYNC 버튼으로 수동 동기화합니다(운영 **승인**). prod 는 Rollout 이라 25% 에서 일시정지하고(Argo CD 화면에서는 `Suspended`), **백그라운드 분석**(업데이트가 끝날 때까지 단계와 상관없이 뒤에서 계속 도는 분석)이 20초마다 새 버전 파드의 다시 시작 수를 묻습니다. 한 번이라도 1 이상이면 분석이 실패하고 Rollout 이 저절로 abort 합니다(⑤ 고장 19).

### ① dev 먼저 2.0 — 커밋만으로

values-dev.yaml 의 버전을 2.0 으로 커밋합니다. SYNC 는 누르지 않습니다(dev 는 자동 동기화).

```powershell
# Gitea → app/values-dev.yaml → tag: "1.0" → "2.0" → 커밋
kubectl get deploy demo -w                          # 30초~1분 안에 바뀌기 시작해 1분 안팎에 2.0 · Ctrl+C
kubectl exec curl -- curl -s demo/
```

나와야 할 화면 (예시)

```text
PS> kubectl exec curl -- curl -s demo/
version  : 2.0      ← dev 는 커밋만으로 (실습 14 ⑤ 에서 켠 자동 동기화)
Argo CD
user1-demo   ✓ Synced to main (8c1d2e0)          user1-prod   ✓ Synced (실습 15 ⑥ 그대로 1.0)
```

**확인** — dev 는 커밋하고 30초~1분 안에 바뀌기 시작해 1분 안팎에 2.0, prod 는 그대로 1.0 이면 됩니다 — 같은 저장소라도 앱마다 값 파일 · 동기화 방식이 다릅니다.

**막히면** — dev 가 그대로면 실습 14 ⑤ 의 자동 동기화가 꺼진 것 → 내 -demo 앱에서 SYNC 버튼.

### ② 같은 버전을 prod 로 — 25%

탭 ① 에 prod 지켜보기를 켜고, values-prod.yaml 의 버전을 2.0 으로 커밋한 뒤 수동 동기화합니다.

```powershell
kubectl exec -it curl -- sh -c 'while true; do curl -sm1 demo-prod/ | grep ver || echo FAIL; sleep 1; done'
# Gitea → app/values-prod.yaml → tag: "1.0" → "2.0" → 커밋   (dev 에서 본 버전을 옮김 = 승격)
# Argo CD → 내 -prod 앱 → REFRESH → DIFF → SYNC → SYNCHRONIZE   (prod 는 수동 동기화 = 승인)
kubectl argo rollouts get rollout demo-prod
```

나와야 할 화면 (예시)

```text
PS> kubectl argo rollouts get rollout demo-prod
Status:          ॥ Paused          Message: CanaryPauseStep
Step:            1/4     SetWeight: 25     ActualWeight: 25
├──# revision:2   ⧉ demo-prod-6ff9dfbcd8   ✔ Healthy   canary   ← 2.0 × 1
│  └──α demo-prod-6ff9dfbcd8-2   AnalysisRun   ◌ Running   ✔ 2   ← 백그라운드 분석 중
└──# revision:1   ⧉ demo-prod-5c588657f6   ✔ Healthy   stable   ← 1.0 × 3
Argo CD:  user1-prod   ॥ Suspended   ✓ Synced     ← 일시정지한 Rollout 은 Suspended
```

**확인** — prod 가 25% 에서 일시정지하고(Argo CD 는 Suspended), 백그라운드 분석(업데이트가 끝날 때까지 뒤에서 계속 도는 분석)이 돌며, 탭 ① 에 1.0 · 2.0 이 섞이면 됩니다.

**막히면** — SYNC 뒤에도 1.0 만이면 DIFF 에 image 줄(…:2.0)이 있었는지 · tag 의 따옴표를 지우면 :2 가 되어 새 파드가 못 뜸.

### ③ 분석이 보는 지표 보기

일시정지한 동안 분석이 보는 지표를 Grafana 에서 같은 쿼리로 보고, AnalysisRun 을 읽습니다.

```powershell
# Grafana 왼쪽 메뉴 Explore → 데이터 소스 Prometheus → Code 입력란에 한 줄 → Run query
kube_pod_container_status_restarts_total{namespace=~"k8s-study-.*", pod=~"demo-prod-.*"}
kubectl get analysisrun
kubectl argo rollouts get rollout demo-prod          # α 줄 ✔ 뒤의 수 = 통과한 측정 수
```

나와야 할 화면 (예시)

```text
브라우저 · Explore
…restarts_total{namespace="k8s-study-user1", pod="demo-prod-6ff9dfbcd8-…"}  0   ← 새 버전 파드
선이 여럿 = 사람마다 demo-prod 파드 넷 · 모두 0   ← 분석은 내 네임스페이스 · 새 버전 파드 줄만 더한다
PS> kubectl get analysisrun
NAME                       STATUS    AGE
demo-prod-6ff9dfbcd8-2     Running   2m     ← 20초마다 묻는 중 (끝은 업데이트가 끝날 때)
```

**확인** — 분석이 보는 지표(새 버전 파드의 다시 시작 수)를 내 눈으로도 보고, 지금 0 이라 분석이 Running(통과 중)이면 됩니다.

**막히면** — Explore 가 Builder 면 Code · No data 면 시간 범위를 Last 15 minutes.

### ④ promote — prod 도 2.0

새 버전을 봤으니 promote 합니다. 50% → 30초 → 100% 와 분석이 끝나는 것을 봅니다.

```powershell
kubectl argo rollouts promote demo-prod             # Argo CD 리소스 트리의 Rollout ⋮ → Resume 도 같음
kubectl argo rollouts get rollout demo-prod --watch  # Healthy 까지 · Ctrl+C
kubectl get analysisrun
```

나와야 할 화면 (예시)

```text
rollout 'demo-prod' promoted
Step: 2/4 (SetWeight 50) → 3/4 (30초) → 4/4      ← 앞의 2 · 3 · 4 = 마친 단계 수
Status:          ✔ Healthy      ← 2.0 × 4 가 이제 stable
demo-prod-6ff9dfbcd8-2     Successful   4m     ← 업데이트가 끝나 분석도 끝
```

**확인** — Healthy · 탭 ① 이 2.0 만 · AnalysisRun 이 Successful 이면 됩니다. dev → prod 한 바퀴가 끝났습니다.

### ⑤ 고장 19 — 분석이 abort 한 카나리

prod 포트를 9090 으로 잘못 커밋하고 SYNC 를 눌러, 누가 abort 하는지 봅니다(우리는 안 누름).

```powershell
# Gitea → app/values-prod.yaml → serverPort: "8080" → "9090" → 커밋
# Argo CD → 내 -prod 앱 → REFRESH → SYNC → SYNCHRONIZE
kubectl argo rollouts get rollout demo-prod --watch  # 1 ~ 2분 · Ctrl+C
```

나와야 할 화면 (예시)

```text
├──# revision:3   ⧉ demo-prod-7b4c9d6f8   ◌ Progressing   canary   ← 9090 · 준비 안 됨
│  └──□ demo-prod-7b4c9d6f8-…   Pod   ◌ Running   ready:0/1,restarts:1   ← 60초에 다시 시작
│  └──α demo-prod-7b4c9d6f8-3  AnalysisRun  ✖ Failed  ✔ 4,✖ 1  ← 앞 네 번은 0 · 다섯 번째에 다시 시작 1
Status:   ✖ Degraded    Message: RolloutAborted: Rollout aborted update to revision 3:
  Background analysis phase error/failed: Metric "restarts" assessed Failed due to failed (1) > failureLimit (0)
└──# revision:2   ⧉ demo-prod-6ff9dfbcd8   ✔ Healthy   stable   ← 2.0 × 4 로 다시
탭 ①  version : 2.0 만 · FAIL 없음
```

**확인** — 아무도 abort 를 누르지 않았는데 분석이 다시 시작 수 1 을 보고 실패해 저절로 abort 됐고(고장 19), 그동안 이전 버전 2.0 이 일했다고 말할 수 있으면 성공.

**막히면** — 3분이 지나도 그대로면 kubectl describe analysisrun · Argo CD 는 Synced 인데 Degraded — git 대로 맞췄지만 앱은 비정상.

### ⑥ git revert — 기록이 남는다

9090 커밋을 Revert 하고 SYNC 를 누른 뒤, 오늘 한 일이 어디에 남았는지 봅니다.

```powershell
# Gitea → 커밋 목록 → 9090 커밋 → 작업 ▾ → Revert → 변경 내용을 커밋
# Argo CD → 내 -prod 앱 → REFRESH → SYNC → SYNCHRONIZE → 위의 HISTORY AND ROLLBACK
kubectl argo rollouts get rollout demo-prod
```

나와야 할 화면 (예시)

```text
Status:          ✔ Healthy     ← stable 로 돌아가는 것이라 단계를 건너뜀
Gitea · 커밋 목록 (위가 최신)
revert …  ·  values-prod 9090  ·  values-prod 2.0  ·  values-dev 2.0  ·  …
Argo CD · HISTORY AND ROLLBACK
배포마다 커밋 해시 한 줄 — 누가 · 언제 · 무엇을 바꿨는지가 이 두 화면에 남음
```

**확인** — 되돌리기도 커밋 한 줄로 남고 prod 가 바로 Healthy 로 돌아오면 됩니다 — 2회차의 '누가 · 언제 · 왜' 질문의 답.

**막히면** — Revert 메뉴를 못 찾으면 serverPort 를 "8080" 으로 다시 고쳐 커밋해도 같음.

### 정리 — 오늘 끝 모습

dev · prod 두 앱이 git 대로 떠 있는지 봅니다. 지우지 않습니다.

```powershell
kubectl get deploy,rollout,pods
```

나와야 할 화면 (예시)

```text
PS> kubectl get deploy,rollout,pods
deployment.apps/demo           2/2     2   2   2h      ← dev 2.0
rollout.argoproj.io/demo-prod  4       4   4   4  40m  ← prod 2.0
pod/curl   1/1   Running   0   20d   (demo 둘 · demo-prod 넷)
```

**확인** — dev demo 2개 · prod demo-prod 4개 · curl 이면 됩니다. 끝나고 할 일은 가이드 맨 아래 '끝나고'.

---

## 고장 났을 때 보는 순서

`get` → `describe` 의 맨 아래 Events → `logs` (`--previous`) → 그래프(Grafana). 오늘은 Argo CD 화면과 `kubectl argo rollouts get rollout` 이 더해집니다.

| 보이는 것 | 뜻 | 먼저 볼 곳 |
|---|---|---|
| Argo CD `OutOfSync` | git 과 클러스터가 다름 (커밋했는데 아직 동기화 전 · 누가 손으로 고침) | DIFF · 자동 동기화가 꺼져 있으면 SYNC 버튼 |
| Argo CD `Synced` 인데 `Degraded` | git 대로 맞췄는데 앱은 비정상 | 리소스 트리에서 파드 → EVENTS · LOGS (1~3회차 순서) · 고칠 땐 Revert 커밋 |
| Argo CD `Suspended` | Rollout 이 단계 사이에서 일시정지하고 기다림 (고장 아님) | `kubectl argo rollouts get rollout` → promote 또는 abort |
| Rollout `Degraded` · `RolloutAborted` | 분석이 실패했거나 사람이 abort (분석이면 Message 에 `Background analysis …` 가 붙음) | `kubectl describe analysisrun` 의 Message · 새 버전 파드의 describe |
| `Error from server (Forbidden)` | 권한 없음 (RBAC) | 문구의 User · 동사 · 자원 · API 그룹 · 네임스페이스 — `kubectl auth can-i` |
| `CreateContainerConfigError` | 컨테이너 설정이 맞지 않음 — 예: root 금지인데 이미지가 root | `kubectl describe pod` 맨 아래 Events |
| `Error` · `CrashLoopBackOff` + 로그 `Read-only file system` | 읽기 전용 파일시스템인데 앱이 쓸 곳이 없음 | `kubectl logs --previous` 의 Caused by 줄 → 그 자리에 emptyDir |
| 응답 없음(타임아웃 · `exit code 28`) | 네트워크 정책이 막음 (거절이 아니라 응답이 안 옴) | `kubectl get networkpolicy` · 보내는 쪽이 어느 네임스페이스인지 |
| `Warning: would violate PodSecurity` | Pod Security 의 restricted 기준에 빠진 줄 (경고만 · 막지 않음) | 문구가 알려 주는 securityContext 줄 |

## 끝나고

마지막 회차입니다. 끝나면 클러스터는 통째로 지워집니다. 내 PC 에서는 kubeconfig 파일 `k8s-study/kubeconfig`와 `accounts.txt` 를 지웁니다. 실습 파일 · 가이드는 공개 저장소(github.com/diqksrk/k8s-study)에 그대로 남아 복습할 수 있습니다.

접속 설정도 지웁니다. 원래 쓰던 쿠버네티스 설정으로 돌아갑니다.

- Windows — `[Environment]::SetEnvironmentVariable("KUBECONFIG", $null, "User")` 를 치고 터미널을 새로 엽니다.
- Mac — `~/.zshrc` 의 `export KUBECONFIG=~/k8s-study/kubeconfig` 줄을 지웁니다.
