# 실습 18. 종합 실습 — 커밋부터 분석까지

이 실습은 파일이 없습니다. 바꾸는 것은 내 Gitea 저장소의 값 파일 둘(`app/values-dev.yaml` · `app/values-prod.yaml`)이고, kubectl 은 보기와 promote 한 번뿐입니다. 단계는 [HANDS_ON_4.md](../../HANDS_ON_4.md) 의 실습 18 입니다. 차트는 [../14-gitops/app](../14-gitops/app) 의 참고용 사본과 같습니다.

1. prod 첫 SYNC — 같은 차트 · values-prod.yaml → Rollout `demo-prod` 1.0 × 4
2. dev 먼저 2.0 — values-dev.yaml 커밋 → 30초~1분 안에 저절로(자동 동기화)
3. 같은 버전을 prod 로 — values-prod.yaml 커밋 → Argo CD 에서 수동 SYNC → 25% 에서 일시정지
4. 분석이 보는 숫자 — Grafana Explore 의 다시 시작 횟수 · `kubectl get analysisrun`
5. promote → 100%
6. 고장 19 (분석이 멈춘 카나리 — 자동 abort) — `serverPort: "9090"` 커밋 → 판정 실패 → 저절로 abort
7. git revert — 되돌리기도 커밋 · 기록은 Gitea 커밋 목록과 Argo CD HISTORY 에
