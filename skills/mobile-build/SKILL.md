---
name: mobile-build
description: Use for implementing mobile features safely with small patches, existing style preservation, TypeScript safety, UI states, platform differences, and tests.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Build

## What This Skill Does

Guides safe implementation of mobile features in React Native, Expo, native iOS, and native Android projects.

## When To Use It

Use when modifying code for screens, hooks, APIs, auth, storage, notifications, native modules, UI polish, tests, or release fixes.

## Inputs To Inspect

- `package.json`, `tsconfig.json`, lint/test scripts
- Existing components, screens, hooks, and services
- Navigation, state, API, auth, storage, and theme files
- `app.json`, `app.config.js`, `eas.json`
- `ios/` and `android/` when present

## Step-By-Step Workflow

1. Load feature-specific skills.
2. Read nearby files before editing.
3. Make the smallest working patch.
4. Preserve existing naming, patterns, styling, and architecture.
5. Keep TypeScript strict and explicit at boundaries.
6. Add UI states for loading, empty, error, offline, and disabled cases.
7. Verify with available tests or a practical manual path.

## Output Format

1. Summary of changes
2. Files changed
3. How to test
4. Notes/risks

## Mobile-Specific Checklist

- iOS and Android are both considered.
- Expo workflow is respected.
- Permissions are justified.
- Sensitive tokens are stored securely.
- API failures and offline states are handled.
- Real-device testing is called out for hardware features.

## Common Mistakes To Avoid

- Rewriting large areas for a small feature.
- Introducing dependencies without a strong reason.
- Hardcoding secrets or API URLs.
- Storing auth tokens in plain AsyncStorage.
- Assuming Expo Go supports native modules.
