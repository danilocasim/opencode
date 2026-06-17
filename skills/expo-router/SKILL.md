---
name: expo-router
description: Use when an Expo app uses Expo Router file-based routing, layouts, route groups, tabs, stacks, dynamic routes, and protected routes.
compatibility: opencode
metadata:
  category: mobile-development
---

# Expo Router

## What This Skill Does

Guides file-based navigation using Expo Router.

## When To Use It

Use when the project has an `app/` directory with `_layout` files, route groups, tabs, stacks, dynamic routes, or protected route logic.

## Inputs To Inspect

- `app/`
- `_layout.tsx` files
- Route groups such as `(tabs)` or `(auth)`
- Dynamic routes such as `[id].tsx`
- Auth/session providers and redirect logic
- Deep linking config

## Step-By-Step Workflow

1. Confirm Expo Router is the active navigation system.
2. Map route files to user flows.
3. Place shared providers at the correct layout level.
4. Use route groups to separate auth, tabs, modals, and onboarding.
5. Keep protected route logic centralized.
6. Avoid mixing manual React Navigation containers unless intentional.

## Output Format

1. Route structure detected
2. Recommended route/layout changes
3. Protected route behavior
4. Platform/deep-link notes
5. Verification steps

## Mobile-Specific Checklist

- Auth redirects avoid protected screen flashes.
- Tabs and stacks match platform expectations.
- Back behavior is checked on Android.
- Deep links open the intended route.
- Loading/session restore state is handled.

## Common Mistakes To Avoid

- Mixing Expo Router and separate navigation containers.
- Putting providers too deep in the route tree.
- Redirecting before session restore completes.
- Overusing route groups without user-flow benefit.
- Forgetting not-found and modal behavior.
