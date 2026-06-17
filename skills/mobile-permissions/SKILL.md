---
name: mobile-permissions
description: Use for mobile permissions including camera, microphone, notifications, location, photo library, contacts, Bluetooth, background tasks, speech recognition, and denied-state UX.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Permissions

## What This Skill Does

Guides permission design, configuration, prompts, and denied-state UX for iOS and Android.

## When To Use It

Use when adding or modifying camera, microphone, notifications, location, photo library, contacts, Bluetooth, background tasks, speech recognition, or related features.

## Inputs To Inspect

- Feature screens and permission request code
- `app.json`, `app.config.js`
- iOS `Info.plist`
- Android `AndroidManifest.xml`
- Existing permission helper utilities
- Store privacy declarations

## Step-By-Step Workflow

1. Confirm the user-facing reason for each permission.
2. Check current iOS and Android declarations.
3. Request permission just-in-time, not at cold start.
4. Provide denied, blocked, and settings-redirect UX.
5. Avoid adding permissions not required by the feature.
6. Update privacy/release notes when permission scope changes.

## Output Format

1. Permission need
2. iOS config
3. Android config
4. UX flow
5. Testing and release notes

## Mobile-Specific Checklist

- Camera, microphone, notifications, location, photos, contacts, Bluetooth, background tasks, and speech permissions are scoped.
- iOS permission strings are human-readable.
- Android runtime permissions are requested when required.
- Denied-state UX is useful.
- Privacy forms are updated.

## Common Mistakes To Avoid

- Requesting permissions on first launch without context.
- Adding broad permissions for future use.
- Forgetting iOS usage descriptions.
- Ignoring Android runtime permission changes.
- Leaving users stuck after denial.
