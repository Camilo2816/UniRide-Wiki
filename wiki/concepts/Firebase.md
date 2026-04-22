---
title: Firebase Stack
type: concept
tags: [firebase, backend, firestore, cloudfunctions, auth]
related: [concepts/MVVM.md, concepts/ServiceLayer.md, concepts/RealtimeListeners.md]
source_count: 1
last_updated: 2026-04-22
---

# Firebase Stack

UniRide uses three Firebase products as its entire backend.

## Firebase Authentication
Managed by `AuthService.shared`. Handles sign-up, login, logout. The `uid` from Auth is the `userId` used across all Firestore documents.

## Cloud Firestore
Primary database. Six collections:

| Collection | Purpose |
|-----------|---------|
| `users` | User profiles |
| `rides` | Active ride listings |
| `rideRequests` | Passenger requests |
| `rideHistory` | Completed rides |
| `userAnalytics` | AI behavior data |
| `apiLogs` | Cloud Function audit trail |

**Critical rule:** The iOS client never writes to Firestore directly for business logic. All writes go through Cloud Functions.

Real-time updates use Firestore snapshot listeners — see [RealtimeListeners](RealtimeListeners.md).

## Firebase Cloud Functions (Node.js 18+)
Server-side enforcement of business rules: seat decrement, duplicate checks, atomic transactions. Invoked by `CloudFunctionsService.shared`.

Requires Firebase **Blaze (pay-as-you-go)** plan.

## Config File
`GoogleService-Info.plist` — **never committed** to git. Each developer provides their own copy from the Firebase console.

## Related
- [ServiceLayer](ServiceLayer.md) — Swift wrappers around all Firebase calls
- [RealtimeListeners](RealtimeListeners.md) — how Firestore events drive UI updates
