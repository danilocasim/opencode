---
name: mobile-api
description: Use for mobile API integration including client structure, auth headers, environment URLs, typed requests/responses, retries, timeouts, error states, offline states, and data-library detection.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile API

## What This Skill Does

Guides robust API integration for mobile apps with typed boundaries, auth, retries, errors, and offline behavior.

## When To Use It

Use for API clients, REST/GraphQL calls, auth headers, environment variables, request/response types, retries, timeouts, error states, offline states, and cache integration.

## Inputs To Inspect

- Existing API client or service layer
- Environment config
- Auth/session code
- TanStack Query, SWR, Zustand, Redux, or Context usage
- Error UI and offline handling
- Tests and mocks

## Step-By-Step Workflow

1. Detect the existing data-fetching and state pattern.
2. Centralize base URL, headers, timeout, and auth behavior.
3. Type request and response shapes.
4. Normalize errors for UI use.
5. Add retries only for safe idempotent operations.
6. Handle offline and unauthorized states.
7. Avoid hardcoded secrets and environment leakage.

## Output Format

1. API pattern detected
2. Client/request design
3. Error/offline handling
4. Auth integration
5. Verification steps

## Mobile-Specific Checklist

- Environment-based API URLs are supported.
- Auth headers are centralized.
- Timeouts are explicit.
- Offline states are visible.
- Token refresh does not loop infinitely.
- Slow networks and app backgrounding are considered.

## Common Mistakes To Avoid

- Raw fetch calls scattered in screens.
- Infinite retry loops.
- Hardcoded production URLs.
- Secrets in client code.
- Ignoring empty and offline states.
