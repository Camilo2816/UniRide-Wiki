---
title: Ride Request Flow
type: feature
tags: [passenger, driver, request, accept, reject]
related: [entities/RideRequest.md, entities/Ride.md, concepts/RealtimeListeners.md]
source_count: 1
last_updated: 2026-04-22
---

# Ride Request Flow

End-to-end flow from passenger requesting a ride to driver accepting/rejecting.

## Views Involved
- Passenger: `RidesView` → `RideDetailView` → `MyRequestsSectionView`
- Driver: `DriverRequestsView` → `DriverRequestsSectionView`
- Post-ride: `RateRideView`, `CompleteRideView`

## ViewModels
`PassengerRidesViewModel`, `RideDetailViewModel`, `MyRequestsViewModel`,
`DriverRequestsViewModel`, `RideInProgressViewModel`

## Flow

```
1. Passenger browses RidesView (AvailableRidesViewModel lists rides)
2. Passenger taps ride → RideDetailView
3. "Request Ride" → RideDetailViewModel calls CloudFunctionsService
4. Cloud Function creates RideRequest (status: pending), checks duplicates
5. Driver's DriverRequestsViewModel receives update via Firestore listener
6. Driver taps Accept/Reject in DriverRequestsView
7. Cloud Function updates RideRequest status + decrements seats if accepted
8. Passenger's MyRequestsViewModel reflects new status via listener
```

## Active Ride

Once accepted and driver starts the ride:
- `RideInProgressView` shown to driver
- `ActiveRideView` shown to passenger
- Both update via real-time Firestore listeners

## Completion

Driver triggers completion → Cloud Function atomically:
- Updates `rides/{rideId}` status to `completed`
- Creates `rideHistory/{id}` record
- Updates `userAnalytics` for all participants

## Rating
Post-completion, `RateRideView` allows passengers to rate the ride.

## Related
- [RideRequest entity](../entities/RideRequest.md)
- [RideHistory entity](../entities/RideHistory.md)
- [RealtimeListeners](../concepts/RealtimeListeners.md)
