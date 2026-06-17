---
name: expo
description: Use for Expo SDK, Expo Go limits, development builds, config plugins, app config, permissions, Expo Doctor, and managed/prebuild/bare workflow decisions.
compatibility: opencode
metadata:
  category: mobile-development
---

# Expo

## What This Skill Does

Guides Expo project decisions, SDK compatibility, configuration, permissions, development builds, and prebuild boundaries.

## When To Use It

Use for Expo SDK work, Expo Router, app config, permissions, config plugins, native module compatibility, Expo Go limitations, development builds, and prebuild decisions.

## Inputs To Inspect

- `package.json`
- Expo SDK version
- `app.json`, `app.config.js`, `app.config.ts`
- `eas.json`
- `ios/` and `android/` presence
- Config plugins and permission declarations

## Step-By-Step Workflow

1. Identify managed, prebuild, or bare workflow.
2. Check SDK version and package compatibility.
3. Determine whether Expo Go is sufficient.
4. Prefer development builds when native modules are required.
5. Use config plugins for native config where possible.
6. Ask before prebuild, dependency upgrades, or native config changes.
7. Run or recommend Expo Doctor for project health.

## Output Format

1. Workflow detected
2. SDK/config findings
3. Native build requirement
4. Recommended action
5. Verification steps

## Mobile-Specific Checklist

- Permission strings and Android permissions are aligned.
- Config plugins are configured.
- Development build need is clear.
- EAS profiles are compatible.
- App identifiers and versioning are not changed accidentally.

## Common Mistakes To Avoid

- Assuming Expo Go supports all native modules.
- Running `expo prebuild` without need.
- Editing generated native files in a managed app without a plan.
- Adding permissions without user-facing need.
- Ignoring plugin installation instructions.
