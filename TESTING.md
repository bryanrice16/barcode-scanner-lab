# Testing standard
## Evidence and environment
Record version, commit, browser/device, standalone vs Safari, engine, render mode, presentation, zoom/method, expected code, condition and cold/warm state. Separate source inspection, automated execution, simulated camera and physical tests. Use pass/fail/not run/not applicable; never infer a pass. No real user data in public fixtures. Serve local checkout; no dependency installation needed for current app. Existing cloud Chromium/Playwright can simulate camera but cannot establish iOS compositor, autofocus, physical scanning or permission behavior.
## Baseline physical tests (0.1.3.2)
Use dedicated C, guide, 1.25x, two matching reads, 1.5s rolling window, 120ms pause, standard formats. Enter known expected UPC before each scan. Run five repeated openings/scans per engine (ZXing and Quagga2), same sample/lighting; alternate engines or record order, distinguish first cold load. Record framing, startup jitter, panning, correct decode, timeout/mismatch, stop/reopen. Repeat zoom 1/1.25/1.5/2 and guide alignment; test background/resume and force-close separately. Export full JSON privately. Five trials are exploratory, not statistically conclusive.
## Automated regression checklist (to implement)
- Syntax, load, pinned libraries, all current version indicators and numeric comparison (0.1.3.10 > 0.1.3.2).
- Valid UPC 036000291452, invalid 036000291453, equivalent EAN 0036000291452; EAN8 namespace, normalization, disabled format, mismatch and confirmation reset/window/strict behavior.
- Simulated startup/stop A/B/C, repeated sessions, cancel, timeout, late stream cleanup, visibility interruption; track ended and no stale session writes.
- Portrait/landscape geometry, guide/full visible crop, zoom compensation and identical recognition extraction across preview modes.
- Synthetic import deduplication including reordered keys, actual file import, old records, malformed data, quota failure, export and native share cancellation.
- Update manifest current/newer/unavailable; preserve history before navigation, block on storage failure; manual/Shortcuts entry.
- For Canvas optimization: callback fallback, no duplicate loop, cancellation, bounded counters, no changed recognition semantics.
## Reporting and release gates
Provide exact commands, fixture provenance, results and limitations. Separate correct recognition from decoded mismatch; exclude camera-only/manual from recognition denominator; report cancellations separately. Compare median startup/scan, failures and preview observations by engine/mode, cold/warm. JSON is primary detailed evidence. Physical acceptance required for camera changes. Review diff and version consistency before authorized merge; verify live version and history-safe update after deployment. Keep previous release available for rollback planning; never overwrite user history.
