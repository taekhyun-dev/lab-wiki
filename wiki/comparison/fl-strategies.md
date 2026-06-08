---
type: comparison
aliases: ["FL 전략 비교"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [fedsap, federated-learning, comparison, baselines]
relates_to:
  - page: "FedSAP"
    rel: benchmarks
---

# FL 전략 비교

[[FedSAP]] 논문이 동일 궤도 시뮬레이터에서 비교한 5개 비동기 FL 전략 (모두 satellite-adapted/global-referenced 형식으로 표현, 차이는 aggregation rule뿐) [^p6][^p7].

## Aggregation rule (Table 1) [^p7]

| 전략 | Buffering | Server LR (η_g) | Per-update 가중치 | Server momentum |
|---|---|---|---|---|
| FedAsync [3] | 1-to-1 (no buffer) | α_max·s(τ_i) | implicit (staleness-decay) | — |
| FedBuff [4] | fixed K | 1.0 | s(τ_i)/Σs(τ_j) | β>0 |
| FedSpace [5] | dynamic K (예측 접촉) | 1.0 | s(τ_i)/Σs(τ_j) | 0 |
| FedOrbit [6] | per-plane FedAvg via ISL | 1.0 (master upload only) | intra-plane mean | — |
| **FedSAP (ours)** | dynamic K | **η_g ∈(0,1] 튜닝** | s(τ_i)/Σs(τ_j) | 0 |

s(τ)=(1+τ)^−0.5. 핵심 차이: FedSAP은 1−η_g를 보존, baseline은 폐기. FedAsync의 암묵 보존 1−α_eff는 가중치 체계에 의해 결정되어 staleness와 독립 튜닝 불가 [^p7].

## 성능 (GS-only, α=0.1, Table 5) [^p12]

| 전략 | Best% | Final% | Rounds | τ̄ | t70(h) | Late std |
|---|---|---|---|---|---|---|
| FedAsync | 74.70 | 72.64 | 587 | 4.82 | 128.8 | 1.98 |
| FedBuff | 66.84 | **46.72** | 215 | 2.10 | N/A | **14.83** |
| FedSpace | 74.67 | 69.61 | 360 | 3.46 | 96.1 | 4.60 |
| FedOrbit | 69.16 | 62.60 | 232 | 6.65 | N/A | 5.30 |
| **FedSAP** (η_g=0.37) | **77.30** | 71.18 | 366 | 3.52 | **84.9** | **1.70** |

## 해석 [^p12]

- **FedSAP**: GS 기반 전략 중 최고 best(+2.6%p), 최저 late std, 최속 t70. η_g 기반 전역보존이 통신량 증가가 아니라 안정성에서 우위 (≈36% 채널 이용률에서 FedBuff +6.6%p, FedSpace +1.2%p) [^p12].
- **FedBuff**: η_g=1로 강한 non-IID에서 발산 (Corollary A2 error floor 일치). 3 seeds에서 final 49.7±11.2%p [^p12].
- **FedAsync**: 암묵적 보존(effective η_g≈0.12)으로 경쟁력 있으나 독립 튜닝 불가 [^p12].
- **FedOrbit**: master-only 업로드 제약으로 최고 staleness(τ̄=6.65), GS 접촉 기회 낭비 [^p12]. (불확실) block-minifloat 기여 제외하고 평가되어 다소 불리할 수 있음 [^p6].
- **FedSpace**: dynamic scheduling으로 FedBuff보다 낫지만 FedSAP에 뒤짐. α≥0.5에서는 best가 FedSAP을 <1%p 앞서나 seed variance·non-IID 저하에서 열세 [^p13].

## 통계적 유의성 (Appendix B, α=0.1, 3 seeds) [^p19]

FedSAP best 76.25±1.09 기준 Cohen's d / Welch's t: vs FedAsync (d=2.39, p≈0.04), vs FedBuff (d=3.78, p≈0.01), vs FedSpace (d=1.12, p≈0.12, n=3로 유의수준 미달). 저자는 "소표본 directional evidence"로 규정 [^p19].

## 출처

[[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] §5.

[^p6]: MDPI_Aerospace.pdf p.6 (§3.6).
[^p7]: MDPI_Aerospace.pdf p.7 (Table 1).
[^p12]: MDPI_Aerospace.pdf p.12 (Table 5).
[^p13]: MDPI_Aerospace.pdf p.13 (통신 효율, α≥0.5).
[^p19]: MDPI_Aerospace.pdf p.19 (Appendix B 유의성).
