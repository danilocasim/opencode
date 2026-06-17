---
name: mobile-notifications
description: Use for push and local notifications with Expo Notifications, Firebase Cloud Messaging, APNs, Android channels, permission timing, disabled notification UX, and background limits.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Notifications

## What This Skill Does

Guides push and local notification setup, permission timing, token registration, channels, and background limitations.

## When To Use It

Use for Expo Notifications, Firebase Cloud Messaging, APNs, Android notification channels, local reminders, push tokens, notification permissions, and notification debugging.

## Inputs To Inspect

- Notification setup and handlers
- `app.json`, `app.config.js`, `eas.json`
- iOS entitlements and APNs config
- AndroidManifest and notification channels
- Backend push token registration
- Permission UX

## Step-By-Step Workflow

1. Identify Expo, FCM, APNs, or native notification path.
2. Request permission at a meaningful moment.
3. Register and refresh push tokens safely.
4. Configure Android notification channels.
5. Handle disabled permissions with useful UX.
6. Document background and delivery limitations.
7. Verify on real devices.

## Output Format

1. Notification type
2. Platform config
3. Permission/token flow
4. Background limitations
5. Verification steps

## Mobile-Specific Checklist

- iOS APNs or Expo push setup is clear.
- Android channels are defined.
- Android 13 notification permission is handled.
- Local notifications work offline when intended.
- Backend token lifecycle is handled.

## Common Mistakes To Avoid

- Testing push only in simulators.
- Requesting notification permission at first launch.
- Forgetting Android channels.
- Assuming background delivery is guaranteed.
- Logging push tokens unnecessarily.
