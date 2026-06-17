---
name: react-native-native-modules
description: Use for React Native native module integration across Expo managed, prebuild, and bare workflows with config plugins, CocoaPods, Gradle, manifests, and rollback.
compatibility: opencode
metadata:
  category: mobile-development
---

# React Native Native Modules

## What This Skill Does

Guides safe integration of native modules into React Native and Expo apps.

## When To Use It

Use when adding or debugging native modules, config plugins, CocoaPods, Gradle changes, AndroidManifest updates, Info.plist changes, or development build requirements.

## Inputs To Inspect

- `package.json`
- Expo workflow and SDK version
- `app.json`, `app.config.js`, `eas.json`
- `ios/Podfile`, `Info.plist`
- Android Gradle files and `AndroidManifest.xml`
- Module installation docs

## Step-By-Step Workflow

1. Detect managed, prebuild, or bare workflow.
2. Confirm Expo Go compatibility.
3. Prefer config plugins for Expo projects.
4. Identify required iOS and Android config changes.
5. Ask before prebuild, Pods, Gradle, or native file edits.
6. Define rollback steps before making changes.
7. Verify on real devices when hardware is involved.

## Output Format

1. Workflow detected
2. Module requirements
3. Native config impact
4. Development build impact
5. Rollback and verification steps

## Mobile-Specific Checklist

- Development build need is explicit.
- iOS Pods are considered.
- Android Gradle and manifest changes are considered.
- Permissions and privacy strings are justified.
- EAS build impact is documented.

## Common Mistakes To Avoid

- Assuming native modules work in Expo Go.
- Editing generated native files without config plugin strategy.
- Skipping rollback planning.
- Ignoring autolinking errors.
- Forgetting release build verification.
