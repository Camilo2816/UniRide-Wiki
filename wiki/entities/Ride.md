---
title: Ride
type: entity
tags: [model, firestore, driver]
related: [entities/RideRequest.md, entities/RideHistory.md, entities/User.md, features/RideCreation.md]
source_count: 1
last_updated: 2026-04-22
---

# Ride

Represents an active ride listing created by a driver.

## Firestore Path
`rides/{rideId}`

## Lifecycle States

```
created → active → in_progress → completed
                 ↘ cancelled
```

## Key Fields

| Field | Type | Notes |
|-------|------|-------|
| `rideId` | String | Auto-generated |
| `driverId` | String | `userId` of driver |
| `origin` | GeoPoint / String | Departure location |
| `destination` | GeoPoint / String | Arrival location |
| `departureTime` | Timestamp | Scheduled departure |
| `availableSeats` | Int | Decremented by Cloud Function on each acceptance |
| `status` | String | See lifecycle above |

## Urgency Extension

[`Ride+Urgency.swift`](../sources/ARCHITECTURE.md) adds computed urgency logic (likely based on `departureTime` proximity) used by [RideRankingService](../concepts/ServiceLayer.md).

## Rules

- `availableSeats` is **only decremented by Cloud Functions**, never by the client.
- A ride transitions to `in_progress` when the driver starts it via a Cloud Function call.

## Related

- [RideRequest](RideRequest.md) — passengers attach requests to a ride
- [RideHistory](RideHistory.md) — created on completion
- [RideCreation feature](../features/RideCreation.md)
