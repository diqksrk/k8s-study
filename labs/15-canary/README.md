# 실습 15. 카나리 배포 — Argo Rollouts

디플로이먼트 대신 Argo Rollouts 의 Rollout 으로 새 버전을 4개 중 1개에만 먼저 내보내고, 보고 나서 나머지를 바꿉니다. 단계는 [HANDS_ON_4.md](../../HANDS_ON_4.md) 의 실습 15 입니다. 명령은 `kubectl argo rollouts …`(실습 0 에서 받은 도구)입니다.

| 파일 | 하는 일 |
|---|---|
| `rollout.yaml` | Rollout canary 1.0 × 4 (25% → 일시정지 → 50% → 30초 → 100%) + 서비스 canary. ② 에서 1.0 을 2.0 으로 고쳐 카나리를 시작합니다 |
| `rollout-broken.yaml` | 고장 15 — 2회차 고장 8 과 같은 새 버전(포트 9090)을 카나리로 |
| `analysis.yaml` | AnalysisTemplate(분석 템플릿) — Prometheus 에 '새 버전 파드가 다시 시작했나' 를 15초마다 세 번 묻는다 |
| `rollout-auto.yaml` | ⑤ — 25% 뒤에 인라인 분석(분석 단계)을 넣은 canary(1.0). 지표가 통과하면 자동으로 promote — 끝까지 |
