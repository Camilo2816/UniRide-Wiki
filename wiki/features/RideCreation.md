---
title: Ride Creation
type: feature
tags: [driver, ride, cloud-function]
related: [entities/Ride.md, concepts/ServiceLayer.md, concepts/MVVM.md]
source_count: 1
last_updated: 2026-04-22
---

# Ride Creation

Flow by which a driver creates and publishes a new ride.

## Views Involved
`CreateRideView` → `TabViewmain`

## ViewModel
`CreateRideViewModel`

## Flow

```
Driver fills CreateRideView
  → CreateRideViewModel validates input
  → CloudFunctionsService.shared.call("createRide", params)
  → Cloud Function writes to `rides/{rideId}` in Firestore
  → ViewModel updates UI state (success / error)
```

## Input Fields
- Origin (via `LocationSearchService`)
- Destination (via `LocationSearchService`)
- Departure time
- Available seats
- Notes (optional)

## Post-Creation
Once created, the ride appears in `AvailableRidesViewModel` for passengers. The driver can see it in `DriverRidesViewModel` / `DriverRidesSectionView`.

## Related
- [Ride entity](../entities/Ride.md)
- [RideRequest feature](RideRequest.md) — passengers can now request this ride
