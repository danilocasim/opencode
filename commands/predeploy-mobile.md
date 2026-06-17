---
description: Run the final mobile pre-deployment checklist across startup, auth, flows, permissions, API/offline, security, versions, IAP, crash analytics, and QA.
agent: release-manager
subtask: true
---

Run a final mobile pre-deployment review for:

$ARGUMENTS

Use `mobile-testing-qa`, `security-privacy`, `mobile-crash-analytics`, `app-store-connect`, `google-play-console`, `eas-build`, and `mobile-payments-iap` as relevant.

Check exactly these gates:

1. App starts successfully.
2. Login/session flow works.
3. Main user flows work.
4. Permissions have correct prompts and denied-state UX.
5. API errors and offline states are handled.
6. Sensitive data is not logged or stored insecurely.
7. iOS build number and Android version code are correct.
8. IAP/subscriptions restore and entitlement logic are checked if used.
9. Crash analytics/logging is configured if used.
10. Manual QA checklist is complete.

Rules:

- Do not run release builds or uploads without approval.
- Do not change signing, bundle ID, package name, product IDs, credentials, or store metadata without approval.
- Mark each gate as Pass, Fail, or Not applicable.
- For each Fail, give the smallest safe fix and owner.
- End with a go/no-go recommendation.

Return:

1. Checklist results
2. Blocking issues
3. Non-blocking risks
4. Required fixes
5. Final go/no-go recommendation
