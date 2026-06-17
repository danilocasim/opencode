---
description: Implement a mobile feature with small, safe, reviewable patches.
agent: build
---

Implement this mobile feature:

$ARGUMENTS

Use the `mobile-build` skill first. Load relevant platform and feature skills, such as `react-native`, `expo`, `expo-router`, `react-navigation`, `mobile-api`, `mobile-auth`, `mobile-storage`, `mobile-permissions`, `mobile-offline-sync`, `react-native-ui`, `ios-native`, or `android-native`.

Rules:

- Inspect existing project structure before editing.
- Make the smallest correct patch.
- Preserve existing style, naming, and architecture.
- Use TypeScript when the project uses TypeScript.
- Do not introduce dependencies unless necessary.
- Do not change signing, bundle ID, package name, product IDs, or release settings without approval.
- Handle loading, error, empty, offline, disabled, and permission-denied states when relevant.
- Verify with tests or a clear manual path.

Return:

1. Summary of changes
2. Files changed
3. How to test
4. Notes/risks
