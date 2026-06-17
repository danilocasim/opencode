---
name: android-native
description: Use for Android native work involving Kotlin, Java, Gradle, AndroidManifest, package names, version codes, permissions, Firebase, AAB/APK, and Play Console tracks.
compatibility: opencode
metadata:
  category: mobile-development
---

# Android Native

## What This Skill Does

Guides native Android work in React Native, Expo prebuild, and bare apps.

## When To Use It

Use for Kotlin, Java, Gradle, `AndroidManifest.xml`, package names, version codes, Android permissions, Firebase, AAB/APK builds, and Play Console tracks.

## Inputs To Inspect

- `android/`
- Gradle files
- `AndroidManifest.xml`
- Package name and version code
- Kotlin/Java files
- Firebase config
- Expo app config when no `android/` folder exists

## Step-By-Step Workflow

1. Check whether native Android folders exist.
2. Respect Expo managed workflow when they do not.
3. Inspect permissions, package name, version code, SDK levels, and signing.
4. Diagnose Gradle, manifest, Firebase, dependency, or release issues.
5. Ask before signing, package name, Gradle major changes, or Play release changes.
6. Verify emulator and real-device behavior.

## Output Format

1. Android context
2. Native/config findings
3. Risk level
4. Proposed action
5. Verification steps

## Mobile-Specific Checklist

- Runtime permissions are handled.
- Notification channels are configured when needed.
- Version code increments for release.
- AAB signing is understood.
- Play Data Safety implications are tracked.

## Common Mistakes To Avoid

- Changing package name casually.
- Reusing version codes.
- Ignoring release-build-only failures.
- Adding broad permissions.
- Forgetting Android 13 notification permission behavior.
