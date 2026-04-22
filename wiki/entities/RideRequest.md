---
title: RideRequest
type: entity
tags: [model, firestore, passenger]
related: [entities/Ride.md, entities/User.md, features/RideRequest.md]
source_count: 1
last_updated: 2026-04-22
---

# RideRequest

A passenger's request to join a specific ride.

## Firestore Path
`rideRequests/{requestId}` (also linked to `rides/{rideId}`)

## Statuses

`pending` → `accepted` | `rejected`

## Key Fields

| Field | Type | Notes |
|-------|------|-------|
| `requestId` | String | Auto-generated |
| `rideId` | String | The ride being requested |
| `passengerId` | String | `userId` of passenger |
| `status` | String | `pending` \| `accepted` \| `rejected` |
| `createdAt` | Timestamp | |

## Flow

1. Passenger calls a Cloud Function → request created as `pending`.
2. Driver sees request in `DriverRequestsView` via real-time Firestore listener.
3. Driver accepts or rejects → Cloud Function updates status and decrements seats if accepted.
4. Passenger's `MyRequestsViewModel` reacts via `@Published` listener.

## Duplicate Check

Cloud Functions enforce that a passenger cannot submit two requests for the same ride.

## Related

- [Ride](Ride.md) — parent ride
- [RideRequest feature flow](../features/RideRequest.md)
