---
type: log
status: active
created: 2026-06-08
updated: 2026-06-08
confidence: verified
tags: [meta, log]
---

# Log — OCTOLAB Research Wiki

시간순 **append-only** 기록. 절대 과거 항목을 수정·삭제하지 않는다 (정정은 새 항목으로).

엔트리 prefix 규약 (greppable):
- `## [날짜] ingest | <소스 제목>`
- `## [날짜] query | <질문 요약>`
- `## [날짜] lint | <요약>`
- `## [날짜] schema | <CLAUDE.md 변경 내용>`

---

## [2026-06-08] schema | wiki 초기화

CLAUDE.md 스키마에 따라 wiki 골격 초기화:
- `wiki/index.md` 생성 (빈 카탈로그).
- `wiki/log.md` 생성 (이 파일).
- `wiki/overview.md` 생성 (synthesis 뼈대, 프로젝트 섹션 placeholder).
- 소스 ingest는 아직 없음 — 구조만.

## [2026-06-08] ingest | FedSAP: Satellite-Adapted Federated Learning with Global Preservation for LEO Constellations

소스: `raw/papers/MDPI_Aerospace.pdf` (Taekhyun Kim, Zizung Yoon — MDPI Aerospace, 2026.06.05, 20p).
- 참고: 사용자는 `raw/papers/fedsap.pdf`로 지칭했으나 실제 파일명은 `MDPI_Aerospace.pdf`. 메타데이터/제목으로 동일 논문 확인.
- dedup: grep 결과 기존 FedSAP source/concept/mission 페이지 없음 (index/overview의 placeholder만). 신규 작성.
- 작성 페이지 (8개):
  - source/fedsap.md
  - mission/fedsap.md
  - concept/eta-g.md ([[η_g 전역보존비]])
  - concept/orbital-fl-staleness.md ([[Orbital FL staleness]])
  - concept/satellite-adapted-pseudo-gradient.md
  - concept/fedsap-convergence-design-rule.md ([[FedSAP 수렴 설계규칙]])
  - comparison/fl-strategies.md ([[FL 전략 비교]])
  - entity/walker-delta-238.md ([[Walker-Delta 238위성군]])
- 갱신: index.md(카탈로그+프로젝트표), overview.md(FedSAP 섹션).
- 핵심 takeaway: η_g를 interpolation 계수로 재해석 + 설계규칙 η_g†∝(Tτ̄²)^−1/3. 결과 GS 77.30% / ISL 81.49% / orbit 84.45% (α=0.1).
- §7 취약점 추적: (1) η_g=0.37 비례상수 — 소스가 명시 인정(C1–C4 미추정), 미해소. (2) 단일 시드 — cross-arch 단일 시드이나 GS/orbit은 3 seeds×3 α 보강. 둘 다 추적 유지.

## [2026-06-08] lint | wiki 상태 점검 (카탈로그/교차참조/고아/누락 cross-ref)

범위: index 카탈로그 ↔ 실제 페이지 일치, FedSAP 페이지 8개 간 wiki-link, 고아 페이지, 누락 cross-ref. (CLAUDE.md §4.3 부분 실행)

자동 수리(명백):
- overview.md frontmatter `type: source`→`overview`, `status: draft`→`active` 수리 (사용자 승인). 내용이 이미 채워져 draft 부정확.

점검 결과:
- ✅ **카탈로그 일치:** 내용 페이지 8개 모두 index에 등재, method/·decision/은 정확히 "없음". 불일치 0.
- ✅ **고아 페이지 0:** 8개 모두 인바운드 링크 ≥1. alias 경유 링크([[ISL ring-of-rings 토폴로지|ISL 토폴로지]]→walker-delta-238)도 정상 해소.
- ✅ **본문 wiki-link 깨짐 0:** 모든 [[ ]] 타겟이 제목/alias로 해소됨.
- ⚠ **dangling typed edge:** `relates_to: FedBuff`가 3개 페이지(source/fedsap, mission/fedsap, concept/satellite-adapted-pseudo-gradient)에 있으나 FedBuff 페이지 부재. FedBuff는 [[FL 전략 비교]] 행으로만 존재. → 제안만, 미수정.
- ⚠ **누락 cross-ref(경미):** source/fedsap.md가 staleness·pseudo-gradient를 상세 다루나 [[Orbital FL staleness]]·[[Satellite-adapted pseudo-gradient]] 역링크 없음. comparison/fl-strategies.md에 FedSAP로의 `relates_to`(benchmarks) 역방향 없음. overview.md `sources: []`이나 본문이 MDPI_Aerospace.pdf 인용 → provenance 공백. → 제안만, 미수정.

조치: 자동 수정은 type/status 오타만. 나머지는 변경 제안으로 사람 검토 대기(§4.3).

## [2026-06-08] lint | 후속 조치 — cross-ref 보강 + FedBuff dangling edge 정리

위 lint 제안에 대한 사람 승인(2번 전부 + 1번 (b)) 후 적용:

**누락 cross-ref 보강(2번):**
- source/fedsap.md: 본문 교차참조에 [[Orbital FL staleness]]·[[Satellite-adapted pseudo-gradient]] 역링크 추가.
- comparison/fl-strategies.md: frontmatter에 `relates_to: FedSAP / benchmarks` 추가(역방향 typed edge).
- overview.md: frontmatter `sources`에 `raw/papers/MDPI_Aerospace.pdf` 추가(provenance 공백 해소).

**FedBuff dangling edge 정리(1번 (b) — 관계 타입 점검 포함):**
- 점검: source/fedsap 본문 근거상 FedSAP가 FedBuff를 특정해 *확장*한다는 명시 근거 약함. FedBuff는 Table 1/§3.6에서 여러 baseline 중 하나로 공통 형식에 편입·비교될 뿐(η_g=1 암묵 케이스).
- source/fedsap, mission/fedsap: `FedBuff / extends` → **단순 baseline 비교로 판정, `benchmarks`로 정정**. 두 페이지 모두 이미 `FL 전략 비교 / benchmarks` 보유 → 중복이므로 FedBuff 블록 제거(기존 엣지로 흡수).
- concept/satellite-adapted-pseudo-gradient: `FedBuff / derived_from` → 본문이 ∆ᵇᵃˢᵉ→∆ˢᵃᵗ 재참조 유도를 명시(p6)하므로 **단순 비교 아님, derived_from 유지**. 타겟만 [[FL 전략 비교]](FedBuff base 형식이 Table 1에 문서화됨)로 재지정 + 본문에 [[FL 전략 비교]] 링크 추가.
- 결과: dangling typed edge 0. (추론) FedBuff 전용 페이지는 차후 소스가 FedBuff를 깊게 다룰 때 생성하는 게 노이즈 적음 — 보류.
