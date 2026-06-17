---
description: Check Android release readiness for EAS, AAB, Play Console, Data Safety, IAP, and QA.
agent: release-manager
subtask: true
---

Prepare Android release readiness for:

$ARGUMENTS

Use `google-play-console`, `android-native`, `eas-build`, `mobile-payments-iap`, `security-privacy`, `mobile-crash-analytics`, and `mobile-testing-qa` as relevant.

Rules:

- Do not run release builds without approval.
- Do not upload to Google Play Console without approval.
- Do not change signing, package name, app ownership, Gradle major versions, Play tracks, or subscription product IDs without approval.
- Check package name, version name, version code, AAB signing, target track, permissions, Data Safety form, IAP/subscriptions, restore purchases, crash analytics, and QA.
- Include Play review risks and rollback plan.

Return:

1. Android release target
2. Version/signing status
3. Track and rollout plan
4. Data Safety/permissions status
5. IAP/subscription status
6. QA and crash analytics status
7. Review risks
8. Go/no-go recommendation
