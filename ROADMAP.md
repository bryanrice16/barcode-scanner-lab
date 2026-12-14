# Roadmap
Status as of 2026-12-14. Milestones are proposals, not promises; owner approves each scope.
| Version | Goal | Status |
|---|---|---|
| 0.1.3.2 | Canvas ZXing/Quagga physical baseline | Pending |
| 0.1.3.3 | Canvas performance, diagnostics, reusable regression tests | Proposed next |
| 0.1.3.4 | Native preview/startup stabilization | Planned |
| 0.1.3.5 | Explicit sizing/lifecycle investigation | Conditional |
| 0.1.3.6 | Compare modes and select preferred rendering | Planned |
| 0.2 | Controlled recognition benchmark | Planned |
| 0.3 | Barcode database benchmark | Planned |
| 0.4 | Edition identification and metadata | Planned |
| 0.5 | Duplicates, upgrades, box sets | Planned |
| 0.6 | Batch and offline queue | Planned |
| 0.7 | Integration readiness | Planned |
## 0.1.3.3 proposed scope
C001 cache layout geometry; C002 avoid redundant style writes; C003 investigate requestVideoFrameCallback; C004 retain requestAnimationFrame fallback; C005 reduce startup allocation/jitter; C006 record recognition crop dimensions; C007 bounded preview timing counters; C008 distinguish cold/warm decoder startup; C009 reusable regression tests; C010 preserve all modes and functionality. Do not change recognition rules, zoom defaults or engines. Compare against baseline on physical device before selecting defaults.
## Later goals
Benchmark known UPC/EAN samples across engines, lighting, packaging and zoom. Evaluate database coverage and exact edition accuracy, free usage limits and terms before integration. Require user confirmation before adding unknown editions; distinguish exact duplicate, upgrade and multi-work box set. Offline queue and eventual sync must not require paid runtime or AI. Proposed benchmark targets (not measured): >=98% recognition, median <2s, >=95% film and >=90% edition identification, zero incorrect automatic additions, 100% duplicate detection.
