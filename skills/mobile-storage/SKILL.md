---
name: mobile-storage
description: Use for mobile storage decisions across AsyncStorage, SecureStore, Keychain, Keystore, MMKV, SQLite, Realm, local files, caching, migrations, and sensitive data.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Storage

## What This Skill Does

Guides safe local storage, cache, persistence, migrations, and sensitive data handling.

## When To Use It

Use for auth token storage, persisted preferences, offline data, local databases, file caches, migrations, and secure storage reviews.

## Inputs To Inspect

- Storage adapters and persistence code
- Auth/session token handling
- Offline/cache code
- AsyncStorage, SecureStore, MMKV, SQLite, Realm, or file usage
- Migration/versioning code
- Privacy-sensitive data flows

## Step-By-Step Workflow

1. Classify data as sensitive, user-generated, cache, preference, or offline source of truth.
2. Use secure storage for sensitive tokens and secrets.
3. Use AsyncStorage or MMKV for non-sensitive preferences.
4. Use SQLite/Realm for relational or high-volume offline data.
5. Define migration and cache invalidation paths.
6. Avoid silent data loss during upgrades or logout.

## Output Format

1. Data classification
2. Storage choice
3. Migration/cache behavior
4. Security considerations
5. Verification steps

## Mobile-Specific Checklist

- Auth tokens are not stored in plain AsyncStorage.
- Logout clears sensitive state.
- Offline data has migration strategy.
- Cache size and eviction are considered.
- Local files avoid leaking sensitive data.

## Common Mistakes To Avoid

- Treating all local storage as secure.
- Storing refresh tokens in plain text.
- Forgetting app upgrade migrations.
- Clearing user-created offline data on logout without warning.
- Letting caches grow without bounds.
