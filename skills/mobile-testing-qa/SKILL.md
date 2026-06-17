---
name: mobile-testing-qa
description: Use for mobile testing and QA including manual checklists, iOS/Android paths, auth, permissions, offline, navigation, API failures, release builds, and real-device testing.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Testing QA

## What This Skill Does

Guides automated and manual QA for mobile apps.

## When To Use It

Use for test plans, regression checklists, unit tests, integration tests, release validation, permissions testing, offline testing, auth testing, and real-device QA.

## Inputs To Inspect

- Test framework and scripts
- Critical user flows
- Auth/session behavior
- Permissions and native features
- API clients and failure states
- Release profiles and QA notes

## Step-By-Step Workflow

1. Identify critical user flows.
2. Add automated tests for deterministic logic.
3. Define manual QA for platform and device behavior.
4. Include iOS and Android paths.
5. Test auth, permissions, offline, navigation, forms, API failures, and release builds.
6. Require real-device testing for hardware and store-sensitive features.
7. Record pass/fail criteria.

## Output Format

1. Test scope
2. Automated test plan
3. Manual QA checklist
4. iOS/Android matrix
5. Release validation checklist

## Mobile-Specific Checklist

- App starts successfully.
- Login/session restore works.
- Main flows work.
- Permissions and denied UX work.
- Offline and API errors are handled.
- Release builds are tested.
- Real devices are used where relevant.

## Common Mistakes To Avoid

- Testing only happy paths.
- Testing only debug builds.
- Skipping Android back behavior.
- Skipping app upgrade tests.
- Ignoring flaky network behavior.
