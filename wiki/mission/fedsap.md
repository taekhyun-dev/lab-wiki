---
type: mission
aliases: ["FedSAP", "FedSAP 미션"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [fedsap, federated-learning, leo, isl, orbital-fl, mission]
relates_to:
  - page: "FL 전략 비교"
    rel: benchmarks
---

# FedSAP

**FedSAP** (Satellite-Adapted Federated Learning with Global Preservation) — LEO 위성군 온보드 federated learning 프로젝트. ISL 확장은 FedSAP+ISL.

> 1차 소스: [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] (`raw/papers/MDPI_Aerospace.pdf`).

## 한 줄 요약

버퍼 기반 비동기 FL이 LEO staleness에서 암묵적으로 η_g=1(직전 global model 폐기)로 동작해 불안정해지는 문제를, **전역보존비 [[η_g 전역보존비]]를 튜닝 가능한 interpolation 계수로 노출**하고 아키텍처별 closed-form 설계규칙([[FedSAP 수렴 설계규칙]])으로 정하는 방법 [^src].

## 핵심 기여

1. 버퍼 기반 pseudo-gradient를 global-reference로 재정식화 → η_g를 interpolation 계수로 재해석. 수렴 bound가 1/(η_g T) descent, η_g² τ̄² staleness, η_g=1 error floor를 노출 [^src].
2. 동일 궤도 시뮬레이터 위에서 FedAsync/FedBuff/FedSpace/FedOrbit 대비 apples-to-apples 비교 ([[FL 전략 비교]]).
3. 3개 아키텍처(GS-only / ISL-augmented / orbit-only)에서 동일 ISL 물리모델·다른 라우팅으로, 아키텍처별 η_g를 수렴 bound에서 도출.

## 결과 요약 (α=0.1)

| 아키텍처 | η_g | Best% | t70(h) | vs FedAsync |
|---|---|---|---|---|
| GS-only | 0.37 | 77.30 | 84.9 | +2.6%p |
| GS + ISL | 0.37 | 81.49 | 42.6 | +6.8%p |
| Orbit-only (M=1) | 0.65 | 84.45 | 5.97 | +9.8%p |

상세 표·출처는 [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] §5.

## 구성 (실험 환경)

- [[Walker-Delta 238위성군]] (570 km, 17×14=238, 주기 96 min), 단일 Seoul GS.
- CIFAR-10 / ResNet-9, Dirichlet α=0.1, 위성당 2,000 샘플. FedProx μ=0.01, τ_max=5.
- [[ISL ring-of-rings 토폴로지|ISL 토폴로지]] (hop 7.1s, greedy relay H_max=3 / static shortest-path).

## 알려진 취약점 (CLAUDE.md §7 — 추적 중)

| 취약점 | 이 소스에서의 상태 |
|---|---|
| **η_g=0.37 비례상수 누락** | 소스가 명시적으로 인정: C1–C4 미추정, 0.37은 경험적 sweep anchor, bound는 scaling-only. 상대형에서 prefactor 소거 [^src-w]. → 실제 원격탐사 데이터/상수 추정은 future work. **여전히 추적 대상.** |
| **단일 시드 실험** | cross-architecture(Table 8)는 단일 시드. 단 GS-assisted·orbit-only는 3 seeds × 3 α로 보강(Appendix B). ISL 독립 η_g sweep은 future work [^src-w]. **부분 완화, 추적 유지.** |

> (추론) 두 취약점 모두 본 논문이 *부분적으로* 보강했으나 완전 해소는 아님. 새 소스(실제 원격탐사 데이터, C1–C4 추정, ISL 독립 sweep, multi-seed cross-arch)가 들어오면 이 표를 갱신할 것.

## 향후 (저자 명시)

adaptive η_g, dynamic master election, multi-master 수렴 확장, 실제 원격탐사 데이터 재검증 [^src].

## 관련 페이지

- 개념: [[η_g 전역보존비]] · [[Orbital FL staleness]] · [[Satellite-adapted pseudo-gradient]] · [[FedSAP 수렴 설계규칙]]
- 비교: [[FL 전략 비교]]
- 엔티티: [[Walker-Delta 238위성군]]

[^src]: [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] (raw/papers/MDPI_Aerospace.pdf, Abstract·§3·§4·Conclusion).
[^src-w]: [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] §6 (p.9, p.15, p.16, p.18).
