---
name: mobile-auth
description: Use for mobile authentication including login, signup, logout, session restore, token refresh, OAuth, magic links, biometrics, protected routes, and secure token storage.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Auth

## What This Skill Does

Guides mobile authentication, session management, secure token storage, and protected navigation.

## When To Use It

Use for login, signup, logout, session restore, token refresh, OAuth, magic links, biometrics, protected routes, and auth-related API integration.

## Inputs To Inspect

- Auth provider and session code
- API client auth headers
- Secure storage usage
- Navigation or routing guards
- Login/signup/logout screens
- Token refresh and unauthorized handling

## Step-By-Step Workflow

1. Identify auth type and token/session model.
2. Store sensitive tokens in secure storage.
3. Restore session before rendering protected screens.
4. Prevent protected screen flashes.
5. Centralize token refresh and unauthorized handling.
6. Clear sensitive state on logout.
7. Test expired sessions and app restarts.

## Output Format

1. Auth model
2. Session flow
3. Secure storage plan
4. Protected route behavior
5. Edge cases and verification

## Mobile-Specific Checklist

- Login, signup, logout, restore, refresh, and unauthorized states work.
- OAuth and magic links handle app linking.
- Biometrics are optional and fallback-safe.
- Protected routes wait for session restore.
- Tokens are not stored in plain AsyncStorage.

## Common Mistakes To Avoid

- Rendering protected screens before auth loads.
- Duplicating token refresh logic.
- Keeping stale user data after logout.
- Treating biometrics as server-side auth.
- Ignoring deep link edge cases.
