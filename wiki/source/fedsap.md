---
type: source
aliases: ["Source — FedSAP (MDPI Aerospace, 2026)", "source/fedsap"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [federated-learning, leo, fedsap, isl, orbital-fl, non-iid]
relates_to:
  - page: "FL 전략 비교"
    rel: benchmarks
---

# Source — FedSAP (MDPI Aerospace, 2026)

> **서지정보** [^p1]
> Taekhyun Kim¹, Zizung Yoon²* — *FedSAP: Satellite-Adapted Federated Learning with Global Preservation for LEO Constellations.* MDPI Aerospace (Version June 5, 2026). ¹한국항공대 인공지능학과(taekhyun.kim@kau.kr), ²한국항공대 스마트드론공학과(교신, z.yoon@kau.ac.kr).
> 파일: `raw/papers/MDPI_Aerospace.pdf` (20 pages). 키워드: LEO satellite constellation; Federated Learning; Inter-Satellite Link; Orbital FL.

이 페이지는 소스 1:1 요약이다. 종합·교차참조는 [[FedSAP]] (mission), [[η_g 전역보존비]], [[Orbital FL staleness]], [[Satellite-adapted pseudo-gradient]], [[FedSAP 수렴 설계규칙]], [[FL 전략 비교]] 참조.

## 1. 문제 (Problem)

LEO 위성군은 지상 데이터 수집이 어려운 지역의 IoT 인프라로 부상하나, raw 데이터 다운링크는 짧은 접촉 윈도우·대역폭·프라이버시 제약을 받음 [^p1]. 온보드 federated learning(FL)이 자연스러운 대안이지만, 기존 FL은 간헐적 LEO 연결의 **staleness(지연)** 와 **통계적 이질성(non-IID)** 에서 붕괴함 [^p1].

핵심 진단: 버퍼 기반 방법(FedBuff, FedSpace, FedOrbit)은 server learning rate를 1로 둠 → pseudo-gradient를 현재 global model 기준으로 재정식화하면 이는 **매 aggregation마다 직전 global model을 폐기**하는 것과 동치 [^p1][^p6]. stale update가 다음 global state를 직접 결정 → 불안정.

## 2. 핵심 아이디어 (Method)

pseudo-gradient를 현재 global model 기준으로 재정식화: ∆ˢᵃᵗ_i = w_t − w_i^tr [^p6]. 서버 업데이트 (Eq. 1):

```
w_{t+1} = w_t − η_g Σ_i α_i ∆ˢᵃᵗ_i = (1−η_g) w_t + η_g Σ_i α_i w_i^tr
```

이 재정식화로 **η_g의 의미가 바뀜** [^p2][^p6]:
- base-referenced(원래 FedBuff): η_g는 step size, global model은 값과 무관하게 보존됨.
- global-referenced(본 논문): η_g는 **interpolation coefficient**, 1−η_g가 직전 global model의 보존 비율. η_g=1이면 완전 대체(버퍼 기반 baseline의 암묵적 동작).

α_i는 staleness-decay 가중치: s(τ)=(1+τ)^−0.5, α_i = s(τ_i)/Σ_j s(τ_j) [^p6].

**저자가 주장하는 novelty**: Eq. 1 자체(한 줄 재작성)가 아니라, reference를 바꾸면 η_g가 **최적값이 아키텍처의 closed-form 함수**가 된다는 인식 [^p6].

## 3. 설계규칙 (Design Rule, Corollary A1)

수렴 bound (Theorem A1) [^p17]:
```
(1/T)Σ‖∇F(w_t)‖² ≤ C1/(η_g T) + C2 σ_G² + C3 η_g² τ̄² + C4 η_g
                     └ descent ┘  └non-IID┘ └staleness drift┘
```
- η_g가 지배하는 두 항(descent C1/(η_g T) ↔ staleness C3 η_g² τ̄²)이 반대 방향 → 내부 최적 존재.
- **설계규칙 (Corollary A1):** η_g† ∝ (1/(T τ̄²))^{1/3} [^p17]. τ̄²=0이면 η_g†=1(동기 FL 복원).
- **Corollary A2 (η_g=1 error floor):** η_g=1이면 C3 τ̄² 항이 T→∞에도 잔존 → 버퍼 기반 방법은 staleness floor를 제거 못 함. η_g†<1이 이 floor를 (η_g†)² 배로 감소 [^p18].

여기서 τ̄²는 **staleness-weighted 2차 모멘트**(평균의 제곱이 아님): τ̄² ≜ Σ_i α_i τ_i² [^p17].

## 4. 시스템 모델

- **Constellation:** Walker-Delta, 570 km, P=17 planes × S=14 sats = **N=238**, 주기 ≈96 min [^p4]. coverage-driven 근사로 산정(λ≈15.3°, 극지 커버용 1 plane 추가) [^p4]. → [[Walker-Delta 238위성군]]
- **GS:** Seoul (37.57°N, 126.98°E), elevation threshold 10°. IoT elevation threshold 30° [^p4][^p10].
- **데이터:** CIFAR-10 / ResNet-9, Dirichlet α (작을수록 강한 non-IID), 위성당 2,000 샘플 [^p5]. IoT 3개 지역: Amazon Forest, Great Barrier Reef, Abisko Tundra [^p4].
- **이벤트:** TLE 기반, 7일, 10초 step, SGP4(Skyfield). τ_i = v_t − v_i, 본 군집에서 τ̄≈3–5 rounds (지상 FL보다 훨씬 큼) [^p5][^p6].
- **local 학습:** FedProx μ=0.01, E=5, lr 0.01→0.001 cosine, batch 128, τ_max=5 [^p10].

### 3개 아키텍처
1. **Ground-assisted (GS-only):** 단일 Seoul GS [^p4].
2. **ISL-augmented:** ring-of-rings ISL(위성당 4 링크), hop 7.1s, greedy 평면간 relay, H_max=3 [^p7][^p8].
3. **Orbit-only:** GS 없이 단일 master(SAT_0, plane 0)가 237 workers 집계, static shortest-path ISL. 배달 평균 54.9s / 최대 81.5s / 최대 9 hops. 학습 주기 3·T_orbit≈4.8h [^p8][^p9].

## 5. 주요 결과 (Results, α=0.1)

### Per-architecture η_g (Table 3) [^p10]
| 아키텍처 | T (rounds) | τ̄ | τ̄² | η_g 사용값 |
|---|---|---|---|---|
| GS-only | 366 | 3.05 | 11.0 | 0.37 (anchor) |
| GS + ISL relay | 707 | 2.33 | 7.85 | 0.37 (예측 0.33, 12% 이내라 anchor 유지) |
| Orbit-only (M=1) | 2,764 | 0.257 | 0.27 | 0.65 |

> **0.37은 ground-assisted sweep에서 얻은 경험적 best 운용점**을 비례상수 anchor로 삼은 것 [^p9]. ISL/orbit은 측정된 (T, τ̄²)를 Corollary A1에 대입해 도출.

### 5전략 비교 (GS-only, Table 5) [^p12]
| 전략 | Best% | Final% | Rounds | τ̄ | t70(h) | Late std |
|---|---|---|---|---|---|---|
| FedAsync | 74.70 | 72.64 | 587 | 4.82 | 128.8 | 1.98 |
| FedBuff | 66.84 | **46.72** | 215 | 2.10 | N/A | **14.83** |
| FedSpace | 74.67 | 69.61 | 360 | 3.46 | 96.1 | 4.60 |
| FedOrbit | 69.16 | 62.60 | 232 | 6.65 | N/A | 5.30 |
| **FedSAP** | **77.30** | 71.18 | 366 | 3.52 | **84.9** | **1.70** |

- FedSAP가 GS 기반 전략 중 최고 정확도(+2.6%p over FedAsync/FedSpace), 가장 빠른 t70, 가장 낮은 late std [^p12].
- FedBuff는 강한 non-IID에서 심각히 발산(final 46.72%, late std 14.83%) — Corollary A2의 error floor와 일치 [^p12].
- FedAsync는 암묵적 보존(α_eff = α_max·(1+τ)^−0.5 → 약 87.8% 보존, effective η_g≈0.12)으로 경쟁력 있는 final 72.64% [^p12]. 단 staleness 함수와 독립적으로 튜닝 불가.

### 아키텍처 progression (Table 8) [^p15]
| 설정 | η_g | Best% | Final% | Rounds | τ̄ | t70(h) | vs baseline |
|---|---|---|---|---|---|---|---|
| Best baseline (FedAsync) | — | 74.70 | 72.64 | 587 | 4.82 | 128.8 | — |
| FedSAP GS-only | 0.37 | 77.30 | 71.18 | 366 | 3.52 | 84.9 | +2.6%p |
| FedSAP + ISL | 0.37 | 81.49 | 75.21 | 707 | 2.63 | 42.6 | +6.8%p |
| Orbit-only | 0.65 | **84.45** | **82.65** | 2,764 | 0.257 | **5.97** | +9.8%p |

- ISL relay: τ̄ 25%↓, rounds ×1.93↑, best +4.19%p, t70 절반 [^p13]. 업로드 99.24%가 ISL 경유, relay당 평균 4.99h 절약 [^p13].
- Orbit-only: near-zero staleness(τ̄=0.257, 25.2%만 τ>0, 최대 staleness 2), T ×7.5↑ [^p13][^p14]. η_g=0.65가 0.37 대비 best +0.84%p (83.61→84.45) — 저-staleness에서 η_g↑가 도움된다는 규칙 방향성 확인 [^p14].
- 세 η_g 값(0.37, 0.37, 0.65) 모두 GS sweep이 식별한 robust region [0.3, 0.7] 내부 [^p15].

### η_g sweep (GS-only, Table 4) [^p11]
η_g=1.0(보존 0%)에서 late std 5.21%/final 67.82%로 악화, η_g=0.1(보존 90%)은 descent항 지배로 t70 165.7h. η_g≈0.37이 best/final/late-std 합동 최적. **[0.3, 0.7]이 robust design region** [^p11].

## 6. 알려진 취약점 관련 (CLAUDE.md §7 추적)

> 이 소스가 연구실 알려진 취약점에 어떻게 작용하는지. 자세한 종합은 [[FedSAP]] mission 페이지.

- **η_g=0.37 비례상수 누락:** 소스가 **명시적으로 인정** — 상수 C1–C4는 경험적으로 추정하지 않았고, bound는 scaling relation η_g†∝(T τ̄²)^{−1/3}에만 사용 [^p18]. 0.37은 이론이 아니라 ground-assisted sweep의 경험적 anchor [^p9]. 상대형(아키텍처 간 비교)에서는 미지 prefactor가 소거됨 [^p18]. (저자 표현: C1–C4 추정은 future work).
- **단일 시드 실험:** cross-architecture 수치(Table 8)는 **설정당 단일 시드** [^p15]. 단 ground-assisted는 Appendix B에서 3 seeds {42,123,7777} × 3 α {0.1,0.5,1.0} = 9 runs로 보강 [^p18]. orbit-only도 α∈{0.1,0.5,1.0} × 3 seeds (9 runs) [^p13]. ISL-augmented의 독립 η_g sweep은 future work [^p16].
- **(불확실)** FedOrbit은 block-minifloat arithmetic 기여를 제외하고 hierarchical aggregation만 평가 → FedOrbit에 다소 불리할 수 있음 [^p6].

## 7. 한계 (저자 명시, Conclusion) [^p16]

- C1–C4 미추정, CIFAR-10이 위성 영상 대용 → Corollary 1은 scaling rule이며 실제 원격탐사 데이터로 재검증 필요.
- 통합된 satellite-adapted 형식으로만 평가 → 원래 base-referenced 형식과의 직접 ablation, ISL 설정 독립 η_g sweep은 future work.
- 향후: adaptive η_g, dynamic master election, multi-master 수렴 확장.

---

[^p1]: MDPI_Aerospace.pdf p.1 (Abstract, §1 Introduction).
[^p2]: MDPI_Aerospace.pdf p.2 (η_g 재정식화의 의미, Contributions).
[^p4]: MDPI_Aerospace.pdf p.4 (§3.1 Constellation, §3.2 Data Collection).
[^p5]: MDPI_Aerospace.pdf p.5 (§3.2–3.4 Dirichlet, event model, FedProx, τ̄≈3–5).
[^p6]: MDPI_Aerospace.pdf p.6 (§3.5 Eq.1, novelty, η_g†=(0.37,0.37,0.65); §3.6).
[^p7]: MDPI_Aerospace.pdf p.7 (Table 1, §3.7 ISL ring-of-rings, hop 7.1s).
[^p8]: MDPI_Aerospace.pdf p.8 (§3.7.2 greedy relay, §3.8 orbit-only single-master).
[^p9]: MDPI_Aerospace.pdf p.9 (M=1 ablation; §4.1 0.37 anchor 설명).
[^p10]: MDPI_Aerospace.pdf p.10 (Table 2 config, Table 3 per-arch η_g).
[^p11]: MDPI_Aerospace.pdf p.11 (Table 4 η_g sweep, robust region).
[^p12]: MDPI_Aerospace.pdf p.12 (Table 5 5-strategy, FedAsync η_g≈0.12).
[^p13]: MDPI_Aerospace.pdf p.13 (Table 6 ISL effect; §4.5 orbit-only robustness).
[^p14]: MDPI_Aerospace.pdf p.14 (Table 7 orbit-only, near-zero staleness).
[^p15]: MDPI_Aerospace.pdf p.15 (Table 8 cross-arch, reproducibility note 단일 시드).
[^p16]: MDPI_Aerospace.pdf p.16 (Conclusion, Limitations and future work).
[^p17]: MDPI_Aerospace.pdf p.17 (Appendix A Theorem A1, Lemma A1, τ̄² 정의).
[^p18]: MDPI_Aerospace.pdf p.18 (Corollary A1/A2, C1–C4 미추정; Appendix B 멀티시드).
