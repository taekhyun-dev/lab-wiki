---
type: concept
aliases: ["Satellite-adapted pseudo-gradient"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [fedsap, federated-learning, pseudo-gradient]
relates_to:
  - page: "FL 전략 비교"
    rel: derived_from
---

# Satellite-adapted pseudo-gradient

[[FedSAP]]의 재정식화 핵심. 원래 FedBuff pseudo-gradient는 위성 i가 학습을 *시작한* 시점의 global model 기준: ∆ᵇᵃˢᵉ_i = w_base_i − w_i^tr [^p6].

위성 환경에서는 τ̄≈3–5라 w_base_i가 현재 w_t와 크게 다를 수 있음 → 먼 parameter 영역에서 계산된 gradient가 현재 loss landscape와 directional mismatch [^p6]. 따라서 **현재 global model 기준**으로 재참조:

```
∆ˢᵃᵗ_i = w_t − w_i^tr
w_{t+1} = w_t − η_g Σ_i α_i ∆ˢᵃᵗ_i = (1 − η_g) w_t + η_g Σ_i α_i w_i^tr   (Eq. 1)
```

- K = buffer size (flush당 집계되는 위성 업로드 수).
- α_i = s(τ_i)/Σ_j s(τ_j), s(τ) = (1+τ)^−0.5 (staleness-decay) [^p6].

이 전환이 [[η_g 전역보존비]]를 step size에서 interpolation 계수로 바꾼다 (해당 페이지 참조). 모든 5개 전략은 이 통일된 satellite-adapted 형식으로 표현되어, 차이가 오직 aggregation rule(η_g)에만 있도록 통제됨 ([[FL 전략 비교]] Table 1) [^p11].

## 출처

[[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] §2.

[^p6]: MDPI_Aerospace.pdf p.6 (§3.5 Eq.1).
[^p11]: MDPI_Aerospace.pdf p.11 (§4.1 통일 형식).
