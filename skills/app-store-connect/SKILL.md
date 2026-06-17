---
name: app-store-connect
description: Use for iOS release readiness including bundle ID, marketing version, build number, TestFlight, App Review notes, screenshots, metadata, privacy labels, permissions, subscriptions, restore purchases, and rejection prevention.
compatibility: opencode
metadata:
  category: mobile-development
---

# App Store Connect

## What This Skill Does

Guides iOS release readiness for App Store Connect and TestFlight.

## When To Use It

Use for iOS releases, TestFlight, App Review notes, screenshots, metadata, privacy nutrition labels, permission strings, subscriptions/IAP, and review rejection prevention.

## Inputs To Inspect

- Bundle ID
- Marketing version and build number
- `app.json`, `app.config.js`, `eas.json`
- iOS permissions and `Info.plist`
- IAP/subscription code and product IDs
- Crash analytics and QA checklist
- App metadata, screenshots, and review notes

## Step-By-Step Workflow

1. Confirm bundle ID, version, and build number.
2. Verify TestFlight build path.
3. Check permission strings and privacy nutrition labels.
4. Review screenshots, metadata, and review notes.
5. Validate IAP/subscriptions and restore purchases when used.
6. Check crash analytics and QA completion.
7. Identify App Review risks.

## Output Format

1. iOS release target
2. Version/build status
3. Metadata/privacy status
4. IAP/subscription status
5. Review risks
6. Go/no-go checklist

## Mobile-Specific Checklist

- Bundle ID is correct.
- Marketing version and build number are correct.
- TestFlight build is validated.
- Permission strings are clear.
- Privacy labels match app behavior.
- Restore purchases works when IAP exists.

## Common Mistakes To Avoid

- Reusing build numbers.
- Missing review notes for login or restricted content.
- Inaccurate privacy labels.
- Broken restore purchases.
- Screenshots that do not match the app.
