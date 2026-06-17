---
name: mega-plan
description: Use for large mobile product planning, MVP scoping, architecture, user flows, phased roadmaps, testing plans, and release-aware build order.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mega Plan

## What This Skill Does

Creates a complete mobile app roadmap from a vague product idea or large feature set.

## When To Use It

Use for MVP planning, product architecture, multi-phase builds, database/API planning, app flow design, and release planning.

## Inputs To Inspect

- `package.json`
- `app.json`, `app.config.js`, `app.config.ts`
- `eas.json`
- `src/`, `app/`, `ios/`, `android/`
- Existing docs, tickets, API clients, auth, storage, and navigation

## Step-By-Step Workflow

1. State the product goal and target users.
2. Identify current framework, workflow, and project maturity.
3. Define core user flows and platform-specific constraints.
4. Propose architecture for navigation, state, API, auth, storage, offline behavior, and native capabilities.
5. Identify data model and API needs.
6. Split work into phases that each produce a usable increment.
7. Add testing, QA, release, security, privacy, and analytics considerations.
8. End with the next best task.

## Output Format

1. Goal
2. Current assumptions
3. Recommended architecture
4. App flow
5. Data model/API needs
6. Implementation phases
7. File/folder impact
8. Testing plan
9. Release considerations
10. Next best task

## Mobile-Specific Checklist

- React Native or Expo workflow is identified.
- iOS and Android differences are called out.
- Auth/session restore is included.
- Offline and API failure states are included.
- Permissions and denied-state UX are included.
- Push/local notifications are planned if needed.
- Camera/OCR, audio, IAP, or native modules call out development build needs.
- App Store and Play release risks are included.

## Common Mistakes To Avoid

- Planning a rewrite before inspecting current structure.
- Ignoring Expo Go limitations.
- Skipping permission, privacy, or store-review implications.
- Adding new state or UI libraries without a reason.
- Treating offline behavior as a late-stage detail.
