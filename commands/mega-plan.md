---
description: Generate a full mobile app, MVP, architecture, or feature roadmap.
agent: mega-plan
---

Create a complete mobile app roadmap for:

$ARGUMENTS

Use the `mega-plan` skill first. Use `mobile-architect` if architecture tradeoffs need specialist review. Use `feature-plan` when breaking the roadmap into implementable feature slices.

Rules:

- Do not edit files.
- Do not run bash commands.
- Inspect existing project structure when available.
- Make reasonable assumptions and state them.
- Prefer React Native and Expo for cross-platform mobile unless the project indicates otherwise.
- Include iOS, Android, API, auth, storage, offline, permissions, notifications, IAP, QA, performance, security, privacy, and release considerations.

Return:

1. Goal
2. Current assumptions
3. Recommended architecture
4. App flow
5. Data model/API needs
6. Implementation phases
7. File/folder impact
8. Testing plan
9. Release considerations
10. Next best task
