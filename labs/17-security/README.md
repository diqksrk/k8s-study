# 실습 17. 보안 기초 — 권한 · root · 정책

단계는 [HANDS_ON_4.md](../../HANDS_ON_4.md) 의 실습 17 입니다. 네임스페이스에는 Pod Security(네임스페이스에 라벨 한 줄로 파드 스펙을 검사) 라벨 `pod-security.kubernetes.io/warn=restricted` 가 붙어 있어서, restricted 기준에 빠진 줄이 있으면 apply 때 Warning 이 나옵니다(경고만 · 막지는 않음).

| 파일 | 하는 일 |
|---|---|
| `root.yaml` | ② root 로 도는 demo(디플로이먼트 `secure`) — securityContext 없음 |
| `nonroot-only.yaml` | ② 고장 16(root 거부) — 'root 로 돌지 마라' 한 줄만. 이미지가 root 라 CreateContainerConfigError |
| `nonroot.yaml` | ② + UID 1000(이미지 안의 ubuntu) |
| `readonly.yaml` | ③ 고장 17(읽기 전용 파일시스템) — + 읽기 전용 파일시스템. Tomcat 이 /tmp 에 못 써서 죽는다 |
| `secure.yaml` | ③ 다 갖춘 설정 — /tmp 에만 emptyDir(파드와 같이 생기고 사라지는 빈 디렉터리) · restricted 가 요구하는 줄 → Warning 없음 |
| `same-ns-only.yaml` | ④ 고장 18(같은 네임스페이스만 — Traefik 까지 막힘) — 같은 네임스페이스 파드가 보낸 것만 받는 네트워크 정책. 옆 네임스페이스 · Traefik 에서 오면 응답 없음(타임아웃) |
| `allow-traefik.yaml` | ⑤ Traefik(traefik 네임스페이스)에서 8080 으로 오는 것을 더 허용하는 네트워크 정책 |

다섯 디플로이먼트 파일은 이름이 모두 `secure` 입니다 — 한 줄씩 더해 가며 같은 것을 고칩니다. 다섯 파일 모두 `strategy: Recreate` 라서 apply 할 때마다 이전 파드를 먼저 내리고 새 파드를 띄웁니다 — `get pods` · `logs --previous` · `exec` 가 늘 파드 하나만 봅니다. 정리는 `kubectl delete deploy secure` 와 `kubectl delete networkpolicy same-ns-only allow-traefik`.
