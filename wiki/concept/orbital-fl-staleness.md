---
type: concept
aliases: ["Orbital FL staleness", "staleness"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [fedsap, federated-learning, staleness, leo]
---

# Orbital FL staleness

**Staleness(지연) τ** — 업로드된 모델이 기준으로 삼은 global model 버전과 현재 버전 간 격차: τ_i = v_t − v_i (current minus base version) [^p5].

## 왜 LEO에서 큰가

궤도 동역학이 위성-지상 접촉을 짧은 가시 윈도우로 제한 → 모델 업데이트가 계산 후 수 라운드 뒤에 도착. 본 군집에서 **τ̄ ≈ 3–5 rounds**, 지상 FL보다 훨씬 큼 [^p5][^p6]. τ_max=5 초과 업데이트는 폐기 [^p5].

## 두 가지 모멘트

- τ̄: 평균 staleness.
- **τ̄² ≜ Σ_i α_i τ_i²**: staleness-weighted 2차 모멘트 (평균의 제곱이 아님!) [^p17]. 수렴 bound의 drift 항을 결정.

## 아키텍처별 실측값 [^p10][^p14]

| 아키텍처 | τ̄ | τ̄² |
|---|---|---|
| GS-only | 3.05 (실험 3.52) | 11.0 |
| GS + ISL | 2.33 (실험 2.63) | 7.85 |
| Orbit-only | 0.257 | 0.27 |

orbit-only는 near-zero staleness: 25.2%만 τ>0, 최대 staleness 2 [^p14]. workers가 학습 직전 ISL로 최신 global model을 다운로드하고 deterministic shortest-path 배달(평균 54.9s)이 빠른 도착을 보장하기 때문 [^p14].

## 영향

staleness는 수렴 bound의 C3 η_g² τ̄² 항을 키움 → [[η_g 전역보존비]]를 낮춰 floor를 (η_g)² 배 감소 ([[FedSAP 수렴 설계규칙]], Corollary A2) [^p18]. ISL relay가 τ̄² 감소 + T 증가로 양쪽 항을 동시에 줄임 [^p13].

## 출처

[[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]].

[^p5]: MDPI_Aerospace.pdf p.5 (§3.4 τ_i 정의, τ̄≈3–5).
[^p6]: MDPI_Aerospace.pdf p.6 (§3.5).
[^p10]: MDPI_Aerospace.pdf p.10 (Table 3).
[^p13]: MDPI_Aerospace.pdf p.13 (ISL effect on τ̄²/T).
[^p14]: MDPI_Aerospace.pdf p.14 (orbit-only near-zero staleness).
[^p17]: MDPI_Aerospace.pdf p.17 (τ̄² 정의 A1).
[^p18]: MDPI_Aerospace.pdf p.18 (Corollary A2).
