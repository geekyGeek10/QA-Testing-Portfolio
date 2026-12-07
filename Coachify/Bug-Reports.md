# Coachify — Defect and observation log

## COA-BUG-001 — Incorrect title in shared link preview
- **Status:** Historical observation; fix unverified
- **Reported date:** 2026-12-06
- **Suggested severity / priority:** Low / Medium
- **Related cases:** COA-TC-003, COA-TC-004
- **Steps:** Share site URL in a private draft; inspect preview title.
- **Expected:** Coachify branding.
- **Actual (historical):** Preview showed Rasbin Coaching.
- **Investigation:** Inspect HTML title, Open Graph metadata and preview cache. Exact cause and fix not confirmed.

## COA-OBS-002 — Index filename visible in URL
- **Status:** Historical usability observation; current state unverified
- **Reported date:** 2026-12-06
- **Related case:** COA-TC-002
- **Expected preference:** Root domain only.
- **Actual (historical):** User reported an index filename visible in the URL.
- **Investigation:** Inspect redirect and hosting directory configuration. Confirm requirement before classifying as a defect.

## COA-OBS-003 — Intermittent hosting accessibility
- **Status:** Historically recovered; cause unconfirmed
- **Reported date:** 2026-12-05
- **Related cases:** COA-TC-001, COA-TC-016
- **Actual (historical):** Site initially did not open normally, opened using Cloudflare WARP, and later worked without WARP.
- **Classification:** Environment/network observation, not a confirmed application bug.
- **Next step:** Compare networks and record browser errors and timestamps if reproducible.

All entries are based on prior project discussions; current execution and evidence are pending.
