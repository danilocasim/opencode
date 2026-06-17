---
name: mobile-crash-analytics
description: Use for crash handling and production debugging with Sentry, Firebase Crashlytics, error boundaries, source maps, production logs, sensitive data redaction, and reproduction steps.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Crash Analytics

## What This Skill Does

Guides crash analytics, production debugging, error boundaries, source maps, and sensitive data redaction.

## When To Use It

Use for Sentry, Firebase Crashlytics, crash reports, production error tracking, source maps, app health, error boundaries, and post-release debugging.

## Inputs To Inspect

- Sentry or Crashlytics setup
- Error boundary implementation
- Source map upload config
- Release/version tagging
- Logging and breadcrumbs
- Sensitive data redaction
- Crash reproduction notes

## Step-By-Step Workflow

1. Identify crash analytics provider and environment setup.
2. Confirm release, version, and build metadata are attached.
3. Ensure source maps or native symbols are uploaded when used.
4. Add error boundaries for recoverable React errors.
5. Redact PII and secrets from logs and breadcrumbs.
6. Define reproduction and triage workflow.

## Output Format

1. Crash tooling detected
2. Gaps and risks
3. Fix recommendations
4. Privacy/redaction notes
5. Verification steps

## Mobile-Specific Checklist

- Sentry or Crashlytics is configured if used.
- Source maps/symbols match release builds.
- Error boundaries protect key UI.
- Sensitive data is redacted.
- Crash reports include version/build/platform.

## Common Mistakes To Avoid

- Uploading source maps for the wrong build.
- Logging tokens or PII.
- Treating error boundaries as crash analytics.
- Ignoring native crashes.
- Shipping without release identifiers.
