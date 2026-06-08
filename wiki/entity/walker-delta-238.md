---
type: entity
aliases: ["Walker-Delta 238위성군", "ISL ring-of-rings 토폴로지", "ISL 토폴로지"]
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: verified
tags: [constellation, walker-delta, leo, fedsap]
---

# Walker-Delta 238위성군

[[FedSAP]] 실험에 사용된 가상 LEO 위성군 [^p4].

| 파라미터 | 값 |
|---|---|
| 토폴로지 | Walker-Delta |
| 고도 | 570 km |
| 궤도면 P | 17 |
| 면당 위성 S | 14 |
| 총 위성 N | **238** |
| 궤도 주기 | ≈96 min |
| GS | Seoul (37.57°N, 126.98°E) |
| GS elevation threshold | 10° |
| IoT elevation threshold | 30° |

## 산정 근거 [^p4]

coverage-driven 근사 (Wertz SMAD, streets-of-coverage). h=570 km, ε=10°에서 per-satellite Earth central angle λ≈15.3° → S≈π/λ≈14, P≈2π/(√3 λ)≈16. 극지 커버용 1 plane 추가 → P=17, S=14, N=238. 시뮬레이션은 SGP4(Skyfield) + TLE, 7일 / 10초 step [^p4][^p5].

## ISL 토폴로지 (ring-of-rings) [^p7]

위성당 최대 4 링크: intra-plane 2 (ring of S=14) + inter-plane 2 (ring of P=17). intra-plane 이웃거리 ≈3,089 km, inter-plane ≈1,096 km (둘 다 laser ISL 범위 내). hop 7.1s (전송 2.1s @100Mbps 26MB + 오버헤드 5.0s + 전파지연 <11ms). Starlink v2 류 영구 laser ISL 가정 [^p7].

## 출처

[[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] §4.

[^p4]: MDPI_Aerospace.pdf p.4 (§3.1).
[^p5]: MDPI_Aerospace.pdf p.5 (§3.3).
[^p7]: MDPI_Aerospace.pdf p.7 (§3.7.1 ISL).
