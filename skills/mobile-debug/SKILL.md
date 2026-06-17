---
name: mobile-debug
description: Use for debugging mobile app errors, build failures, simulator/emulator issues, Expo, Metro, Gradle, Xcode, dependency conflicts, and crashes.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Debug

## What This Skill Does

Provides an evidence-first debugging workflow for mobile app runtime and build problems.

## When To Use It

Use for app crashes, red screens, Metro errors, Expo errors, EAS failures, Xcode failures, Gradle failures, dependency conflicts, emulator/simulator issues, and device-only bugs.

## Inputs To Inspect

- Exact error message and stack trace
- Reproduction steps and affected platform
- `package.json`, lockfile, native config, and build profiles
- Recent diffs and related source files
- Metro, Expo, Xcode, Gradle, EAS, simulator, emulator, or crash logs

## Step-By-Step Workflow

1. Capture symptom and reproduction.
2. Classify the failure as JavaScript, native iOS, native Android, Expo config, dependency, network, signing, or device issue.
3. Identify likely root cause with evidence.
4. Apply the narrowest safe fix.
5. Avoid cache wipes and upgrades unless evidence supports them.
6. Verify on the affected platform.
7. Add prevention notes.

## Output Format

1. Symptom
2. Likely root cause
3. Evidence
4. Fix applied or proposed
5. Verification steps
6. Prevention notes

## Mobile-Specific Checklist

- Platform, device, OS version, and build type are identified.
- Expo Go versus development build is checked.
- Native folders are inspected only when present.
- Signing and credentials are not changed without approval.
- Release-build-only behavior is considered.

## Common Mistakes To Avoid

- Trying random upgrades.
- Deleting lockfiles or native folders as a first step.
- Ignoring exact log lines.
- Confusing simulator behavior with device behavior.
- Fixing symptoms without validating root cause.
