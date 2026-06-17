---
name: mobile-payments-iap
description: Use for in-app purchases and subscriptions including App Store and Play products, receipt validation, restore purchases, entitlements, sandbox testing, unavailable products, and paywall UX.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Payments IAP

## What This Skill Does

Guides in-app purchases, subscriptions, paywalls, entitlement checks, receipt validation, and store testing.

## When To Use It

Use for App Store subscriptions, Play subscriptions, product IDs, purchase flows, restore purchases, receipt validation, entitlement logic, sandbox testing, and paywall UX.

## Inputs To Inspect

- IAP library and purchase code
- Product IDs and entitlement mapping
- Backend receipt validation
- Paywall UI
- Restore purchase flow
- App Store Connect and Play Console product setup

## Step-By-Step Workflow

1. Confirm products and subscription groups.
2. Keep product IDs stable and approved by the user.
3. Fetch products and handle unavailable products.
4. Validate receipts server-side when possible.
5. Do not rely on client-only entitlement logic.
6. Implement restore purchases.
7. Test sandbox, interrupted purchases, refunds, expired subscriptions, and app reinstall.

## Output Format

1. Product model
2. Purchase/restore flow
3. Entitlement validation
4. Store setup checks
5. Testing plan

## Mobile-Specific Checklist

- App Store and Play product IDs match code.
- Restore purchases is visible.
- Subscription status is verified after app restart.
- Unavailable products have user-friendly fallback.
- Receipt validation and entitlement logic are not client-only.

## Common Mistakes To Avoid

- Changing product IDs without approval.
- Granting entitlements only from local state.
- Forgetting restore purchases.
- Testing only with successful purchase paths.
- Shipping paywalls before products are approved.
