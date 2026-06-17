---
name: feature-plan
description: Use for planning one mobile feature before code changes, including affected files, implementation order, edge cases, and verification.
compatibility: opencode
metadata:
  category: mobile-development
---

# Feature Plan

## What This Skill Does

Produces a tight implementation plan for one mobile feature without writing code.

## When To Use It

Use before building screens, forms, navigation, API calls, auth flows, storage, permissions, notifications, camera/OCR, voice/audio, IAP, or offline sync.

## Inputs To Inspect

- Relevant screen, route, component, and hook files
- Existing API, auth, storage, and state patterns
- Navigation files and route definitions
- Tests and QA documentation
- Native config when permissions or native modules are involved

## Step-By-Step Workflow

1. Restate the requested behavior.
2. Identify affected files and existing patterns.
3. Decide state/data flow and UI states.
4. Note platform differences and permissions.
5. Plan the smallest safe patch sequence.
6. Include edge cases.
7. Define verification steps.

## Output Format

1. Understanding
2. Files to inspect
3. Proposed approach
4. Step-by-step implementation
5. Edge cases
6. Verification steps

## Mobile-Specific Checklist

- Loading, empty, error, offline, disabled, and success states are covered.
- iOS and Android behavior is considered.
- Permissions and denied-state UX are included when relevant.
- Auth/session restore behavior is included when relevant.
- Release-build differences are considered for native features.

## Common Mistakes To Avoid

- Planning code before reading existing patterns.
- Expanding scope beyond the feature.
- Adding new libraries for one screen.
- Forgetting API failure and offline states.
- Ignoring small-screen and keyboard behavior.
