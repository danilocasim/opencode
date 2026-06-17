---
name: react-native-ui
description: Use for mobile UI polish, safe areas, spacing, typography, loading/empty/error states, accessibility, dark mode, responsive layouts, and native feel.
compatibility: opencode
metadata:
  category: mobile-development
---

# React Native UI

## What This Skill Does

Guides mobile UI/UX polish for React Native and Expo apps.

## When To Use It

Use for screens, layout, spacing, typography, safe areas, accessibility, dark mode, native-feeling interactions, and UI states.

## Inputs To Inspect

- Existing components and design tokens
- Theme, typography, color, and spacing files
- Screen layouts and scroll containers
- Safe area and keyboard handling
- Accessibility patterns
- Dark mode support

## Step-By-Step Workflow

1. Preserve the existing visual system.
2. Fix usability before decoration.
3. Check safe areas, keyboard, scroll, and touch targets.
4. Add loading, empty, error, offline, disabled, and success states.
5. Validate light/dark mode and accessibility.
6. Keep UI changes small and coherent.

## Output Format

1. UI problem
2. Proposed or applied polish
3. Accessibility notes
4. iOS/Android notes
5. Verification steps

## Mobile-Specific Checklist

- Safe areas are respected.
- Touch targets are at least practical mobile size.
- Text supports dynamic type where possible.
- Contrast is acceptable.
- Keyboard does not cover forms.
- Lists handle empty and loading states.

## Common Mistakes To Avoid

- Adding a new UI library for one screen.
- Creating generic, template-looking layouts.
- Ignoring Android status/nav bars.
- Forgetting disabled and error states.
- Using tiny touch targets.
