# Attendify — Manual test plan

**Prepared for:** Rasbin Baral | **Status:** Draft, execution pending

## Objective
Evaluate implemented user-facing features, identify defects and record reproducible evidence.

## Scope
Theme management, navigation, demo authentication (if implemented), dashboard, responsive UI and browser compatibility. Biometric recognition, real attendance records and backend security are excluded.

## Approach
- Smoke test availability first; then functional, negative, exploratory and regression checks.
- Use Chrome or Edge, another browser if available, and mobile/tablet DevTools viewports.
- Record actual browser/version, OS, build or commit, URL and date in the execution summary.
- Use dummy accounts only. Do not send real messages or change production data.

## Entry and exit criteria
Entry: accessible build, implemented features identified, safe test data available. Exit: all applicable cases attempted, defects linked, blockers recorded and outstanding risks disclosed. Passing all tests is not assumed.

## Deliverables
20 planned test cases in Test-Cases.xlsx, bug reports, evidence and an execution summary. Mark unavailable features N/A or Blocked with a reason.
