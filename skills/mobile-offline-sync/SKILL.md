---
name: mobile-offline-sync
description: Use for offline-first mobile apps with local-first writes, sync queues, retry logic, conflict handling, sync status, background limitations, and data-loss prevention.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Offline Sync

## What This Skill Does

Guides offline-first behavior, local writes, sync queues, conflict handling, retries, and sync UX.

## When To Use It

Use for apps that must work with poor connectivity, local-first data entry, background sync, queued writes, cached reads, conflict resolution, or offline status UI.

## Inputs To Inspect

- Local database or storage layer
- API client and mutation code
- Network status handling
- Sync queue implementation
- Conflict handling
- User-visible sync status

## Step-By-Step Workflow

1. Define which data must work offline.
2. Separate server state, local drafts, and queued mutations.
3. Use local-first writes when user data must not be lost.
4. Add retry with backoff and idempotency keys where appropriate.
5. Surface sync status and conflict resolution.
6. Respect background execution limits.
7. Test app kill, restart, offline, flaky network, and duplicate submissions.

## Output Format

1. Offline scope
2. Local data model
3. Sync queue design
4. Conflict strategy
5. Verification steps

## Mobile-Specific Checklist

- No silent data loss.
- Sync status is visible.
- Conflicts are handled.
- Retries are bounded.
- Background limits are acknowledged.
- Logout behavior protects local data.

## Common Mistakes To Avoid

- Treating cache as durable offline storage.
- Dropping queued writes on app restart.
- Infinite retry loops.
- Silent conflict overwrites.
- Assuming background sync always runs.
