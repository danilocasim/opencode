---
name: react-native
description: Use for React Native components, screens, hooks, TypeScript, navigation integration, platform-specific behavior, and native-module-aware mobile code.
compatibility: opencode
metadata:
  category: mobile-development
---

# React Native

## What This Skill Does

Guides React Native app development across components, screens, hooks, navigation, platform behavior, and native module boundaries.

## When To Use It

Use for React Native UI, app logic, platform-specific behavior, hooks, navigation, TypeScript types, and native module integration checks.

## Inputs To Inspect

- `package.json`
- `src/`, `app/`, `components/`, `screens/`, `hooks/`
- Navigation setup
- `ios/`, `android/`, `app.json`, `app.config.js`
- `tsconfig.json` and existing test files

## Step-By-Step Workflow

1. Detect Expo versus bare React Native.
2. Detect TypeScript and navigation system.
3. Reuse existing component and hook patterns.
4. Keep screen logic readable and move reusable logic into hooks only when needed.
5. Use `Platform.OS` for small platform branches.
6. Use `.ios.tsx` and `.android.tsx` only for materially different implementations.
7. Validate loading, error, empty, and offline UI states.

## Output Format

1. Project pattern detected
2. Implementation guidance or change
3. Platform-specific notes
4. Verification steps

## Mobile-Specific Checklist

- Safe areas and keyboard behavior are handled.
- Touch targets are large enough.
- Platform-specific code is justified.
- Navigation params are typed when TypeScript is used.
- Native module requirements are documented.

## Common Mistakes To Avoid

- Overusing platform-specific files.
- Mixing navigation systems without a migration plan.
- Adding native dependencies without checking Expo workflow.
- Ignoring Android back behavior.
- Forgetting accessibility labels and roles.
