---
description: Check iOS release readiness for EAS, TestFlight, App Store Connect, privacy, IAP, and QA.
agent: release-manager
subtask: true
---

Prepare iOS release readiness for:

$ARGUMENTS

Use `app-store-connect`, `ios-native`, `eas-build`, `mobile-payments-iap`, `security-privacy`, `mobile-crash-analytics`, and `mobile-testing-qa` as relevant.

Rules:

- Do not run release builds without approval.
- Do not upload to App Store Connect without approval.
- Do not change signing, provisioning, bundle ID, app ownership, StoreKit products, or subscription product IDs without approval.
- Check bundle ID, marketing version, build number, permissions, privacy nutrition labels, IAP/subscriptions, restore purchases, TestFlight, screenshots, review notes, crash analytics, and QA.
- Include App Review rejection risks and rollback plan.

Return:

1. iOS release target
2. Version/build status
3. Signing/TestFlight status
4. Metadata/privacy status
5. IAP/subscription status
6. QA and crash analytics status
7. Review risks
8. Go/no-go recommendation
