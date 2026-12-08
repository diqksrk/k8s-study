# 실습 15. 카나리 배포 — Argo Rollouts

디플로이먼트 대신 Argo Rollouts 의 Rollout(디플로이먼트 자리에 쓰는 오브젝트 · 카나리 단계를 적을 수 있음)으로 새 버전을 4개 중 1개에만 먼저 내보내고, 보고 나서 나머지를 바꿉니다(카나리 배포). 단계는 [HANDS_ON_4.md](../../HANDS_ON_4.md) 의 실습 15 입니다. 명령은 `kubectl argo rollouts …`(실습 0 에서 받은 도구)입니다.

| 파일 | 하는 일 |
|---|---|
| `rollout.yaml` | Rollout canary 1.0 × 4 (25% → 일시정지 → 50% → 30초 → 100%) + 서비스 canary. ② 에서 1.0 을 2.0 으로 고쳐 카나리를 시작합니다 |
| `rollout-broken.yaml` | 고장 15 — 2회차 고장 8 과 같은 새 버전(포트 9090)을 카나리로 |
| `analysis.yaml` | AnalysisTemplate(무엇을 · 몇 초마다 · 어떤 값이면 통과인지 적은 파일) — Prometheus 에 '새 버전 파드가 다시 시작했나' 를 15초마다 세 번 묻는다 |
| `rollout-auto.yaml` | ⑤ — 25% 뒤에 단계 분석(카나리 단계 사이에 끼워 넣은 분석 · 끝나야 다음 단계로)을 넣은 canary(1.0). 분석이 통과하면 사람 대신 자동으로 promote — 끝까지 |

⑥ 은 같은 카나리를 이번엔 Argo CD 로 합니다. 첫 줄에서 ① ~ ⑤ 의 canary(`rollout-auto.yaml` · `analysis.yaml`)를 지워 파드 자리를 비우고, 브라우저(Argo CD)에서 내 `-prod` 앱을 처음 동기화하면 내 Gitea 저장소의 차트([../14-gitops/app](../14-gitops/app) 와 같은 내용)대로 Rollout `demo-prod` 4개가 뜹니다. `demo-prod` 는 지우지 않고 실습 18 에서 이어 씁니다.
