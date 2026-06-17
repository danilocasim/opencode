---
description: Plan a specific mobile feature before building.
agent: plan
---

Plan this mobile feature before implementation:

$ARGUMENTS

Use the `feature-plan` skill first. Load the most relevant mobile skill based on the feature, such as `react-native`, `expo`, `mobile-auth`, `mobile-api`, `mobile-storage`, `mobile-notifications`, `mobile-camera-ocr`, `mobile-voice-audio`, `mobile-payments-iap`, `mobile-offline-sync`, or `react-native-ui`.

Rules:

- Do not edit files.
- Do not run bash commands.
- Inspect existing project structure first.
- Keep scope tight.
- Preserve existing architecture, naming, and style.
- Identify affected files and safe patch order.
- Include iOS and Android edge cases.

Return:

1. Understanding
2. Files to inspect
3. Proposed approach
4. Step-by-step implementation
5. Edge cases
6. Verification steps
