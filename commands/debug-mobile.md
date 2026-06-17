---
description: Debug mobile runtime, build, Expo, EAS, Xcode, Gradle, simulator, emulator, and crash issues.
agent: debugger
---

Debug this mobile issue:

$ARGUMENTS

Use the `mobile-debug` skill first. Load relevant skills based on evidence: `react-native`, `expo`, `eas-build`, `ios-native`, `android-native`, `mobile-crash-analytics`, `mobile-api`, or `mobile-permissions`.

Rules:

- Inspect logs and exact error messages first.
- Identify symptom, likely root cause, evidence, fix, and verification.
- Avoid random dependency upgrades.
- Avoid destructive commands.
- Ask before deleting files, changing credentials, changing signing, running release builds, or modifying native identifiers.
- Prefer narrow fixes with clear evidence.
- Consider Expo Go versus development build, simulator versus device, debug versus release, and iOS versus Android differences.

Return:

1. Symptom
2. Likely root cause
3. Evidence
4. Fix applied or proposed
5. Verification steps
6. Prevention notes
