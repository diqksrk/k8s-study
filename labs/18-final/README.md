# 실습 18. 종합 실습 — 커밋부터 분석까지

이 실습은 파일이 없습니다. 바꾸는 것은 내 Gitea 저장소의 값 파일 둘(`app/values-dev.yaml` · `app/values-prod.yaml`)이고, kubectl 은 보기와 promote 한 번뿐입니다. 단계는 [HANDS_ON_4.md](../../HANDS_ON_4.md) 의 실습 18 입니다. 차트는 [../14-gitops/app](../14-gitops/app) 의 참고용 사본과 같습니다.

prod 는 실습 15 ⑥ 에서 이미 첫 동기화를 해 두었습니다 — Rollout `demo-prod` 1.0 × 4 에서 시작합니다(아직이면 Argo CD 에서 내 `-prod` 앱의 SYNC 버튼부터).

1. dev 먼저 2.0 — values-dev.yaml 커밋 → 30초~1분 안에 저절로(자동 동기화)
2. 같은 버전을 prod 로 — values-prod.yaml 커밋(승격) → Argo CD 에서 SYNC 버튼으로 수동 동기화(승인) → 25% 에서 일시정지
3. 분석이 보는 지표 — Grafana Explore 의 다시 시작 수 · `kubectl get analysisrun`
4. promote → 100%
5. 고장 19 (분석이 abort 한 카나리) — `serverPort: "9090"` 커밋 → 백그라운드 분석 실패 → 아무도 안 눌러도 저절로 abort
6. git revert — 되돌리기도 커밋 · 기록은 Gitea 커밋 목록과 Argo CD HISTORY 에
