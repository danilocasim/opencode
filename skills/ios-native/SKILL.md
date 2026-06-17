---
name: ios-native
description: Use for iOS native work involving Xcode, Swift, Objective-C, CocoaPods, Info.plist, signing, provisioning, bundle IDs, build numbers, permissions, StoreKit, and TestFlight.
compatibility: opencode
metadata:
  category: mobile-development
---

# iOS Native

## What This Skill Does

Guides native iOS work in React Native, Expo prebuild, and bare apps.

## When To Use It

Use for Xcode, Swift, Objective-C, CocoaPods, `Info.plist`, signing, provisioning, bundle IDs, build numbers, iOS permissions, StoreKit, and TestFlight.

## Inputs To Inspect

- `ios/`
- `Podfile`, `.xcodeproj`, `.xcworkspace`
- `Info.plist`, entitlements
- Bundle ID and build number
- Swift/Objective-C native module files
- Expo app config when no `ios/` folder exists

## Step-By-Step Workflow

1. Check whether native iOS folders exist.
2. Respect Expo managed workflow when they do not.
3. Inspect permission strings and entitlements.
4. Diagnose Pods, Xcode, signing, provisioning, or StoreKit issues.
5. Ask before signing, provisioning, bundle ID, StoreKit, or App Store changes.
6. Verify simulator and real-device behavior.

## Output Format

1. iOS context
2. Native/config findings
3. Risk level
4. Proposed action
5. Verification steps

## Mobile-Specific Checklist

- `NS*UsageDescription` strings are present and human-readable.
- Build number increments for upload.
- StoreKit sandbox and restore purchases are considered.
- Push entitlements are aligned if notifications are used.
- Real-device testing is planned for camera, push, IAP, biometrics, and audio.

## Common Mistakes To Avoid

- Editing signing settings casually.
- Forgetting `Info.plist` privacy strings.
- Treating simulator success as device success.
- Changing bundle ID without approval.
- Skipping TestFlight validation.
