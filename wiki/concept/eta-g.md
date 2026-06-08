---
type: concept
aliases: ["η_g 전역보존비", "η_g", "global preservation ratio"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [fedsap, federated-learning, eta-g, global-preservation]
---

# η_g 전역보존비

**η_g (global preservation ratio)** ∈ (0, 1] — [[FedSAP]]의 핵심 설계 변수. satellite-adapted(global-referenced) pseudo-gradient 형식에서 server update의 interpolation 계수 [^p6].

```
w_{t+1} = (1 − η_g) w_t + η_g Σ_i α_i w_i^tr
```

- **1 − η_g** = 직전 global model의 보존 비율(preserved fraction).
- **η_g = 1** → w_{t+1} = Σ_i α_i w_i^tr, 직전 global model 완전 폐기. 버퍼 기반 방법(FedBuff/FedSpace/FedOrbit)이 satellite 환경에 적응될 때의 암묵적 동작 [^p6].

## reference 전환이 의미를 바꾼다 [^p2][^p6]

- **base-referenced** (원래 FedBuff, ∆ = w_base − w^tr): η_g는 step size. global model은 η_g 값과 무관하게 보존됨.
- **global-referenced** (FedSAP, ∆ˢᵃᵗ = w_t − w^tr): η_g는 interpolation 계수. 1−η_g가 보존 비율.

(추론) 따라서 "η_g<1" 자체는 새롭지 않고, reference 전환으로 η_g가 *튜닝 가능한 손잡이*가 된다는 점이 핵심 — 소스도 동일 입장 [^p6].

## 최적값은 아키텍처의 함수

설계규칙은 [[FedSAP 수렴 설계규칙]] 참조: η_g† ∝ (1/(T τ̄²))^{1/3} [^p17]. 실측 (T, τ̄²)로 아키텍처별 도출:

| 아키텍처 | η_g |
|---|---|
| GS-only | 0.37 (경험적 anchor) |
| GS + ISL | 0.37 |
| Orbit-only | 0.65 |

robust region은 [0.3, 0.7] — 세 값 모두 이 안에 위치 [^p11][^p15].

## 비교점

FedAsync는 α_eff = α_max·(1+τ)^−0.5 가중치로 약 87.8% 보존 → **effective η_g ≈ 0.12** [^p12]. 단 이는 staleness 함수의 부산물이라 독립 튜닝 불가 (FedSAP과의 차별점).

## 출처

상세 표·맥락은 [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]].

[^p2]: MDPI_Aerospace.pdf p.2.
[^p6]: MDPI_Aerospace.pdf p.6 (§3.5 Eq.1).
[^p11]: MDPI_Aerospace.pdf p.11 (Table 4 robust region).
[^p12]: MDPI_Aerospace.pdf p.12 (FedAsync effective η_g).
[^p15]: MDPI_Aerospace.pdf p.15 (Table 8).
[^p17]: MDPI_Aerospace.pdf p.17 (Corollary A1).
