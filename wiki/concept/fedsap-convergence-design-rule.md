---
type: concept
aliases: ["FedSAP 수렴 설계규칙"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [fedsap, convergence, design-rule, theory]
---

# FedSAP 수렴 설계규칙

[[FedSAP]]의 수렴 분석(Appendix A)과 거기서 나오는 [[η_g 전역보존비]] 설계규칙.

## 수렴 bound (Theorem A1) [^p17]

```
(1/T) Σ ‖∇F(w_t)‖² ≤ C1/(η_g T) + C2 σ_G² + C3 η_g² τ̄² + C4 η_g
                       └descent┘   └non-IID┘ └staleness drift┘
```

핵심 단계는 **drift lemma (Lemma A1):** D̄²_t ≤ η_g² U² τ̄² [^p17]. η_g² 인자가 staleness 항으로 전파됨. 가정 (A1)–(A5)는 표준 비동기 FL 가정 [^p17].

## 설계규칙 (Corollary A1) [^p17]

η_g가 지배하는 두 항(descent C1/(η_g T) ↔ staleness C3 η_g² τ̄²)이 반대 방향 → 내부 최적:

```
η_g† ∝ (1 / (T τ̄²))^{1/3}
```

τ̄²=0이면 η_g†=1 (동기 FL 복원). **상한(upper bound)으로부터의 설계 가이드라인**이지 F의 진짜 최소화점에 대한 주장은 아님 [^p17].

## η_g=1 error floor (Corollary A2) [^p18]

η_g=1이면 C3 τ̄² 항이 T→∞에도 잔존 → 버퍼 기반 방법(FedBuff/FedSpace/FedOrbit)은 global-reference 형식에서 staleness floor를 제거 못 함. η_g†<1이 floor를 (η_g†)² 배 감소 — 부분 전역보존의 원리적 근거 [^p18].

## ⚠ 비례상수 누락 (CLAUDE.md §7 추적)

상수 **C1–C4는 경험적으로 추정되지 않음** [^p18]. bound는 오직 scaling relation η_g† ∝ (T τ̄²)^{−1/3}에만 사용됨. 따라서:

- GS-only η_g=0.37은 **이론적 도출이 아니라** ground-assisted sweep의 경험적 best 운용점을 비례상수 **anchor**로 삼은 것 [^p9].
- ISL(0.37)·orbit-only(0.65)는 측정 (T, τ̄²)를 상대형에 대입해 도출 — 미지 prefactor가 상대형에서 소거되므로 *아키텍처 간 shift*는 결정 가능 [^p18].
- C1–C4를 측정 gradient 통계에서 추정하면 anchor sweep 없이 새 아키텍처에 적용 가능 → **future work** [^p18].

(추론) 즉 절대 η_g 값은 여전히 1회의 경험적 anchor sweep에 의존한다. 이 비례상수 공백은 연구실이 추적하는 알려진 취약점이며 본 소스가 이를 명시적으로 인정하나 해소하지는 않음.

## 출처

[[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] §3, §6, §7.

[^p9]: MDPI_Aerospace.pdf p.9 (§4.1 0.37 anchor).
[^p17]: MDPI_Aerospace.pdf p.17 (Theorem A1, Lemma A1, Corollary A1).
[^p18]: MDPI_Aerospace.pdf p.18 (Corollary A2, C1–C4 미추정).
