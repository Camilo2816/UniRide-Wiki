---
title: RideHistory
type: entity
tags: [model, firestore, completed]
related: [entities/Ride.md, entities/User.md, entities/UserAnalytics.md]
source_count: 1
last_updated: 2026-04-22
---

# RideHistory

Immutable record of a completed ride. Created atomically by a Cloud Function when a ride is marked complete.

## Firestore Path
`rideHistory/{historyId}`

## Key Fields

| Field | Type | Notes |
|-------|------|-------|
| `rideId` | String | Original ride |
| `driverId` | String | |
| `passengers` | Array | List of accepted `userId`s |
| `origin` / `destination` | String | |
| `completedAt` | Timestamp | |
| `rating` | Number? | Filled after `RateRideView` |

## Creation Rule

Created exclusively by Cloud Function during ride completion — **never** by the client directly. This guarantees atomic creation alongside analytics updates.

## Related

- [UserAnalytics](UserAnalytics.md) — updated in the same Cloud Function transaction
- [RateRideView](../features/RideRequest.md) — rating submitted post-ride
