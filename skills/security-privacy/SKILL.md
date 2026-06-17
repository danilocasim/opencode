---
name: security-privacy
description: Use for mobile security and privacy review including secure storage, token handling, secrets exposure, API keys, permission minimization, privacy policy impact, local data protection, logs, and compliance.
compatibility: opencode
metadata:
  category: mobile-development
---

# Security Privacy

## What This Skill Does

Guides mobile security and privacy review for production apps.

## When To Use It

Use before release, when adding auth/storage/API/permissions, when integrating analytics/crash reporting, or when reviewing privacy and compliance risk.

## Inputs To Inspect

- Auth/session and token storage
- API clients and environment config
- Local storage and databases
- Permissions and native config
- Logs, analytics, and crash reporting
- IAP/payment flows
- Privacy policy and store declarations

## Step-By-Step Workflow

1. Identify sensitive data and where it flows.
2. Check secure storage for tokens and secrets.
3. Search for exposed API keys and hardcoded secrets.
4. Review permissions for least privilege.
5. Review logs and crash breadcrumbs for sensitive data.
6. Map app behavior to privacy policy and store forms.
7. Prioritize high-impact fixes.

## Output Format

1. Findings by severity
2. Evidence
3. Recommended fixes
4. Store/privacy impact
5. Verification steps

## Mobile-Specific Checklist

- Tokens are stored securely.
- Sensitive data is not logged.
- Permissions are minimized.
- API keys are not treated as secrets if embedded in client code.
- Local data is protected and cleared appropriately.
- Privacy labels and Data Safety forms are accurate.

## Common Mistakes To Avoid

- Storing refresh tokens in AsyncStorage.
- Shipping secrets in client bundles.
- Over-requesting permissions.
- Logging PII to analytics or crash tools.
- Ignoring privacy disclosure changes.
