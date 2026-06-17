---
name: google-play-console
description: Use for Android release readiness including package name, version code, version name, AAB signing, testing tracks, production release, Data Safety, permissions, subscriptions, and Play review.
compatibility: opencode
metadata:
  category: mobile-development
---

# Google Play Console

## What This Skill Does

Guides Android release readiness for Google Play Console.

## When To Use It

Use for Android releases, internal/closed/open testing, production rollout, AAB signing, Data Safety form, permission declarations, subscriptions, and Play review readiness.

## Inputs To Inspect

- Package name
- Version code and version name
- `app.json`, `app.config.js`, `eas.json`
- Android permissions and manifest
- AAB signing setup
- Subscription product IDs
- Data Safety form inputs
- QA checklist and release notes

## Step-By-Step Workflow

1. Confirm package name, version name, and version code.
2. Verify AAB signing and target track.
3. Check internal, closed, open, or production release path.
4. Review permissions and Data Safety answers.
5. Validate subscriptions/IAP when used.
6. Confirm release notes, rollout plan, and rollback path.
7. Identify Play review risks.

## Output Format

1. Android release target
2. Version/signing status
3. Track and rollout plan
4. Data Safety/permissions status
5. Subscription status
6. Go/no-go checklist

## Mobile-Specific Checklist

- Package name is correct.
- Version code increments.
- AAB is signed correctly.
- Internal testing is complete.
- Data Safety form matches app behavior.
- Permission declarations are justified.

## Common Mistakes To Avoid

- Reusing version codes.
- Uploading APK when AAB is required.
- Inaccurate Data Safety answers.
- Missing permission declarations.
- Skipping staged rollout for risky releases.
