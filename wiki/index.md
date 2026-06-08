---
type: index
status: active
created: 2026-06-08
updated: 2026-06-08
confidence: verified
tags: [meta, catalog]
---

# Index — OCTOLAB Research Wiki

이 페이지는 wiki 내용 카탈로그다. **ingest마다 갱신**한다.
ingest된 소스마다 갱신한다. 현재 1개 소스 ingest됨 (FedSAP).

## 프로젝트별 빠른 진입

| 프로젝트 | 미션 페이지 | 상태 |
|---|---|---|
| FedSAP (LEO federated learning) | [[FedSAP]] | active |
| Venus CubeSat (stereo 미션) | _(미작성)_ | — |
| Jetson camera pipeline | _(미작성)_ | — |
| VLEO-Simulator (디지털 트윈) | _(미작성)_ | — |
| TRL assessment | _(미작성)_ | — |
| 기타 (PN guidance, Clarity-1, 광학 원격탐사) | _(미작성)_ | — |

## 카탈로그 (타입별)

### source/ — 소스별 1:1 요약
- [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] — FedSAP 논문 요약 (`raw/papers/MDPI_Aerospace.pdf`) (active, verified)

### concept/ — 개념
- [[η_g 전역보존비]] — FedSAP 전역보존비/interpolation 계수 (active, verified)
- [[Orbital FL staleness]] — LEO FL staleness τ, τ̄² 2차 모멘트 (active, verified)
- [[Satellite-adapted pseudo-gradient]] — global-reference pseudo-gradient 재정식화 (active, verified)
- [[FedSAP 수렴 설계규칙]] — 수렴 bound·Corollary A1/A2·η_g†∝(Tτ̄²)^−1/3 (active, verified)

### entity/ — 엔티티
- [[Walker-Delta 238위성군]] — FedSAP 실험 위성군 (570km, 17×14=238) (active, verified)

### mission/ — 프로젝트·미션
- [[FedSAP]] — LEO 위성군 federated learning 프로젝트 (active, verified)

### method/ — 방법론
_(없음)_

### comparison/ — 비교
- [[FL 전략 비교]] — FedAsync/FedBuff/FedSpace/FedOrbit/FedSAP 5전략 (active, verified)

### decision/ — 설계·연구 결정
_(없음)_

---

## 사용법 (LLM 관리자용)

- 새 소스 ingest 시: `wiki/source/`에 요약 작성 → 관련 페이지 갱신 → **이 카탈로그 갱신** → `log.md` append.
- 갱신 전 항상 `grep`으로 중복 확인 (idempotent ingest, CLAUDE.md §4.1).
- 카탈로그 항목 형식: `- [[페이지명]] — 한 줄 설명 (status, confidence)`.
