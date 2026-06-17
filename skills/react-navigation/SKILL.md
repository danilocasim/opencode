---
name: react-navigation
description: Use when an app uses React Navigation stacks, tabs, drawers, nested navigators, typed params, deep linking, and navigation consistency.
compatibility: opencode
metadata:
  category: mobile-development
---

# React Navigation

## What This Skill Does

Guides navigation structure using React Navigation.

## When To Use It

Use when the app uses `@react-navigation/*`, stack navigators, tab navigators, drawer navigators, nested navigators, typed route params, or deep linking.

## Inputs To Inspect

- Navigation container setup
- Stack, tab, and drawer navigator files
- Route param types
- Deep linking config
- Auth gating and session restore logic
- Screen files using navigation params

## Step-By-Step Workflow

1. Identify root navigator and nested navigators.
2. Check whether route params are typed.
3. Keep auth, app, modal, and onboarding flows clear.
4. Avoid passing large objects as route params.
5. Check deep links and Android back behavior.
6. Keep screen options consistent.

## Output Format

1. Navigation structure detected
2. Route typing recommendations
3. Flow changes
4. Deep link/back behavior notes
5. Verification steps

## Mobile-Specific Checklist

- Stack, tab, and drawer behavior is platform-appropriate.
- Protected screens do not flash before auth loads.
- Android back behavior is correct.
- Params are serializable.
- Deep links restore expected state.

## Common Mistakes To Avoid

- Nesting navigators unnecessarily.
- Passing non-serializable params.
- Duplicating route names.
- Hiding auth race conditions.
- Mixing Expo Router without a clear migration.
