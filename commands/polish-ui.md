---
description: Improve mobile UI/UX polish, accessibility, states, layout, and perceived performance.
agent: ui-polisher
subtask: true
---

Polish this mobile UI/UX:

$ARGUMENTS

Use the `react-native-ui` skill first. Use `mobile-performance` when the polish affects rendering, lists, images, startup, animations, or responsiveness.

Rules:

- Respect the existing design system and styling approach.
- Do not add a new UI library unless already used or explicitly requested.
- Improve usability before decoration.
- Make the UI feel native on iOS and Android.
- Check safe areas, keyboard behavior, touch targets, empty states, loading states, error states, offline states, dark mode, and accessibility.
- Keep changes focused and reviewable.

Return:

1. UI issue
2. Polish applied
3. Files changed
4. Accessibility/platform notes
5. Verification steps
