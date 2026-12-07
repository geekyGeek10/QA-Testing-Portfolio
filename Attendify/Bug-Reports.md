# Attendify — Defect log

## ATT-BUG-001 — Page interruption on theme switch
- **Status:** Historically reported fixed; fresh retest pending
- **Suggested severity:** Medium; **priority:** High
- **Reported date:** 2026-12-04
- **Related cases:** ATT-TC-001, ATT-TC-002, ATT-TC-020
- **Precondition:** Attendify running with theme toggle available.
- **Steps:** Open the site; click theme toggle; observe the browser.
- **Expected:** Theme changes without interrupting the page.
- **Actual (historical):** Browser briefly displayed a site-unreachable message, then returned with theme changed.
- **Resolution (historical):** HTML/JavaScript logic was investigated; commenting out suspected code stopped the symptom while theme switching continued working.
- **Root cause:** Exact offending lines not available; do not claim a confirmed cause.
- **Verification:** User reported the issue disappeared. Current build, browser, screenshot and independent retest are pending.
