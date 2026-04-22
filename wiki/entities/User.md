---
title: User
type: entity
tags: [model, firestore, auth]
related: [entities/Ride.md, entities/UserAnalytics.md, concepts/Firebase.md]
source_count: 1
last_updated: 2026-04-22
---

# User

Represents an authenticated university student in UniRide.

## Firestore Path
`users/{userId}`

## Fields

| Field | Type | Notes |
|-------|------|-------|
| `userId` | String | Firebase Auth UID |
| `name` | String | Display name |
| `role` | String | `"driver"` \| `"passenger"` \| `"both"` |
| `email` | String | University email |
| driver info | Object | Set only when role includes driver |

## Role Logic

A user with role `"both"` can create rides **and** request rides. The app UI adapts tabs and actions based on this role.

## Session

[`UserSession.shared`](../concepts/ServiceLayer.md) holds the authenticated user's `userId`, `name`, `role`, and driver info for the lifetime of the app session. All ViewModels read from this singleton.

## Related

- [UserAnalytics](UserAnalytics.md) — behavior data linked by `userId`
- [Ride](Ride.md) — driver's userId stored on each ride
- [AuthService](../concepts/ServiceLayer.md) — manages login/logout
