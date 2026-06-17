---
name: eas-build
description: Use for EAS Build profiles, iOS credentials, Android signing, bundle IDs, package names, build numbers, version codes, TestFlight, AAB/APK, and build failures.
compatibility: opencode
metadata:
  category: mobile-development
---

# EAS Build

## What This Skill Does

Guides EAS Build setup, profile review, versioning, credentials, build diagnosis, and store submission readiness.

## When To Use It

Use for `eas.json`, cloud builds, iOS credentials, Android signing, TestFlight, APK/AAB generation, failed builds, and release profile checks.

## Inputs To Inspect

- `eas.json`
- `app.json`, `app.config.js`, `app.config.ts`
- Bundle identifier and Android package name
- iOS build number and Android version code
- EAS build logs
- Native folders and config plugins

## Step-By-Step Workflow

1. Identify target profile: development, preview, or production.
2. Check app identifiers and versioning.
3. Verify iOS credential and Android signing expectations.
4. Diagnose failures from the first meaningful log error.
5. Ask before credentials, signing, release builds, or uploads.
6. Recommend the safest build command only after readiness checks.

## Output Format

1. Build target
2. Profile findings
3. Version/signing findings
4. Failure diagnosis or readiness result
5. Next build/submit steps

## Mobile-Specific Checklist

- iOS bundle ID is correct.
- Android package name is correct.
- iOS build number increments.
- Android version code increments.
- AAB is used for Play release.
- TestFlight path is clear for iOS beta.

## Common Mistakes To Avoid

- Running production builds before QA.
- Changing credentials without approval.
- Reusing version codes.
- Ignoring config plugin failures.
- Treating local debug success as release readiness.
