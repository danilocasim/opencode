---
name: mobile-performance
description: Use for mobile performance including startup time, re-render reduction, FlatList, FlashList, image optimization, bundle size, animation performance, memory, and main thread blocking.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Performance

## What This Skill Does

Guides practical mobile performance improvements focused on user-visible bottlenecks.

## When To Use It

Use for slow startup, janky lists, excessive re-renders, large images, bundle size issues, animation jank, memory pressure, slow APIs, and crash prevention.

## Inputs To Inspect

- Startup path and navigation root
- List components and item renderers
- Image usage and caching
- State subscriptions
- Animations
- API/cache behavior
- Bundle and native module configuration

## Step-By-Step Workflow

1. Identify the user-visible symptom.
2. Prefer measurement over guesses.
3. Optimize startup and critical interactions first.
4. Use FlatList/FlashList correctly for large lists.
5. Reduce unnecessary re-renders with state boundaries before memoization.
6. Optimize images and avoid main-thread blocking.
7. Verify on release builds and low-end Android when possible.

## Output Format

1. Bottleneck
2. Evidence
3. Recommended fix
4. Risk/tradeoff
5. Verification steps

## Mobile-Specific Checklist

- Startup time is protected.
- Large lists are virtualized.
- Images are compressed and sized.
- Animations avoid JS thread jank.
- Memory usage is considered.
- Release builds are tested.

## Common Mistakes To Avoid

- Adding `useMemo` and `useCallback` everywhere.
- Optimizing non-critical screens first.
- Rendering large lists with `ScrollView`.
- Loading full-resolution images.
- Testing performance only in debug mode.
