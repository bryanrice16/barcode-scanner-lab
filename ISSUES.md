# Issue register
Evidence labels: source verified (Codex orientation), device reported, hypothesis, pending validation. No root cause inferred solely from correlation.
| ID | Issue | Evidence / next action | Status |
|---|---|---|---|
| CAM-01 | A/B intermittent narrow or distorted preview | Device: 2/5 abnormal each; investigate dimensions, orientation and compositor; compare actual pixels | Open |
| CAM-02 | C startup jitter/panning lag | Device reported; source: per-frame layout/style/draw; investigate frame callbacks and caching | Open |
| CAM-03 | Permission after force-close | Device reported; no same-session repeat prompt; platform behavior unconfirmed | Investigate |
| CAM-04 | Readiness may precede stable dimensions | Source: 150ms settle, no consecutive-frame stability check | Hypothesis |
| REC-01 | Canvas actual recognition | ZXing/Quagga physical tests outstanding | Pending |
| REC-02 | Small recognition crop | Simulated 224x127; log actual crop and output sizes; do not assume iPhone same | Open |
| REC-03 | Quagga JPEG/main-thread overhead | Source verified; performance impact unmeasured | Investigate |
| REC-04 | ZXing symbology acceptance and suppressed exceptions | Source verified; separate scoped fix after rendering work | Deferred |
| DIAG-01 | Aspect metrics ambiguous | A CSS box, C hidden video; add mode-aware metrics | Open |
| DIAG-02 | Cold/warm timing and mixed aggregate counts | Separate correct decoded, mismatch, cancelled, camera-only and manual | Open |
| TEST-01 | No committed automated tests | Establish synthetic regression suite | Open |
| REL-01 | Version duplicated across source | Check all current indicators; preserve intentional historical references | Open |
| DATA-01 | Storage quota/import limit mismatch | Preserve history; test failure paths with disposable data | Deferred |
| OFF-01 | CDN dependence/no dedicated offline cache | Evaluate before integration | Deferred |
| UX-01 | No explicit persistent preferences | Preserve current defaults; separate feature | Deferred |
## Resolved / verified
0.1.3.1 update controls and history restoration accepted by owner; duplicate file import not tested then. 0.1.3.2 update acceptance 7/7 reported; default zoom and all modes available. Codex synthetic duplicate merge passed, not real file import. C framing passed five initial camera-only openings, not proof of universal reliability.
