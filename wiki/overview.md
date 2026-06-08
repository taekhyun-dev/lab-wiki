---
type: overview
status: active
created: 2026-06-08
updated: 2026-06-08
sources:
  - raw/papers/MDPI_Aerospace.pdf
confidence: inferred
tags: [meta, synthesis, overview]
---

# Overview — OCTOLAB Research Wiki

전체 종합(synthesis) 페이지. 개별 페이지 위에서 프로젝트 간 연결·전체 그림을 제공한다.
**아직 소스가 ingest되지 않아 모든 섹션은 placeholder다.** ingest가 진행되면 각 섹션을 사실 + 출처로 채운다.

> 본문 규칙(CLAUDE.md §2–3): 모든 사실 주장에 출처(provenance)를 달고, 사실/`(추론)`/`(불확실)`을 구분한다. 출처 없는 주장은 쓰지 않는다.

## 연구실 개요

한국항공대 OCTOLAB — 위성 시스템 공학. 다중 동시 프로젝트. _(상세는 ingest 후)_

## 프로젝트

### FedSAP — LEO 위성군 Federated Learning
Satellite-Adapted FL with Global Preservation. ISL 확장은 FedSAP+ISL.
- 미션 페이지: [[FedSAP]] · 1차 소스 [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]]
- 핵심 아이디어: 버퍼 기반 FL이 LEO staleness에서 암묵적 [[η_g 전역보존비|η_g]]=1(직전 global model 폐기)로 불안정 → η_g를 튜닝 가능한 interpolation 계수로 노출, 설계규칙 η_g†∝(Tτ̄²)^−1/3로 아키텍처별 결정 ([[FedSAP 수렴 설계규칙]]).
- 핵심 결과 (CIFAR-10/ResNet-9, α=0.1, [[Walker-Delta 238위성군|238-sat]]): GS-only 77.30% / ISL 81.49% / orbit-only(M=1, η_g=0.65) 84.45% best [^fedsap]. 5전략 비교는 [[FL 전략 비교]].
- 알려진 취약점 (CLAUDE.md §7): η_g=0.37 비례상수 누락 — 소스가 명시 인정(C1–C4 미추정, 0.37은 경험적 anchor), 미해소; 단일 시드 — cross-arch는 단일 시드이나 GS/orbit은 3 seeds×3 α로 보강. **추적 유지.**

[^fedsap]: [[Source — FedSAP (MDPI Aerospace, 2026)|source/fedsap]] (raw/papers/MDPI_Aerospace.pdf, Table 5–8).

### Venus CubeSat — 3기 편대 Stereo 미션
Main + Sub-1 + Sub-2. FOV sweep / σ_z 모델링.
- 미션 페이지: _(미작성)_
- 핵심 결론: GSD=20 km에서 σ_z ≤ 1 km는 물리적으로 불가능 (CLAUDE.md §7) — 출처 ingest 후 인용.
- SWIR stereo: 79.5 km cloud top 저대비(~0.08) 난점.

### Jetson Camera Pipeline
DALSA Nano-C2420 + `sw_jetson` 스택, ZMQ 스트리밍.
- 미션 페이지: _(미작성)_

### VLEO-Simulator — 위성 디지털 트윈
CesiumJS + MATLAB + Python WebSocket relay.
- 미션 페이지: _(미작성)_

### TRL Assessment — 국산 위성 서브시스템 성숙도
구조 / EPS / 추진.
- 미션 페이지: _(미작성)_
- 주의: 국산 vs 수입 의존 구분 유지 (우주급 다접합 태양전지 TRL 3–4 국산, CLAUDE.md §7).

### 기타
PN guidance(유도법칙), Clarity-1 리버스엔지니어링, 광학 원격탐사 이론.

## 프로젝트 간 연결 (cross-project)

_(추론) ingest 후 공통 개념(GSD, stereo geometry, 광학 모델 등)을 통한 프로젝트 간 연결을 여기 종합한다._

## 열린 질문 / 데이터 공백

- 첫 ingest 후 채운다 (lint에서 웹서치로 메울 공백 추적, CLAUDE.md §4.3).
