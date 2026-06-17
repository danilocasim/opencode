---
name: mobile-state-management
description: Use for mobile state decisions across local state, global state, Zustand, Redux, Context, TanStack Query, server state, UI state, and avoiding overengineering.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile State Management

## What This Skill Does

Guides state management decisions for mobile apps without overengineering.

## When To Use It

Use when choosing between local state, Context, Zustand, Redux, TanStack Query, SWR, persisted state, or server-state caching.

## Inputs To Inspect

- Existing state libraries
- Server-state fetching and caching
- Auth/session state
- Navigation state
- Persisted settings or offline state
- Screen and component local state

## Step-By-Step Workflow

1. Separate UI state, server state, session state, and persisted local data.
2. Prefer local state for screen-only behavior.
3. Prefer server-state libraries for API cache and mutations if already used.
4. Use global state only for cross-screen app state.
5. Avoid introducing a new state library unless current patterns fail.
6. Keep persistence explicit and migration-safe.

## Output Format

1. State categories
2. Existing pattern
3. Recommended ownership
4. Persistence needs
5. Verification steps

## Mobile-Specific Checklist

- Session restore is handled.
- Offline state is durable when needed.
- Global state does not cause broad re-renders.
- Server cache invalidation is clear.
- Navigation state is not overloaded.

## Common Mistakes To Avoid

- Putting all state in global stores.
- Using Context for high-frequency updates.
- Mixing server state and UI state.
- Adding Redux/Zustand for one screen.
- Persisting sensitive data insecurely.
