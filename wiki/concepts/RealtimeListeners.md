---
title: Real-time Listeners
type: concept
tags: [firestore, reactive, swiftui, publishers]
related: [concepts/Firebase.md, concepts/MVVM.md]
source_count: 1
last_updated: 2026-04-22
---

# Real-time Listeners

Firestore snapshot listeners + SwiftUI's reactive system keep the UI always in sync with the database without manual refresh calls.

## Pattern

```swift
// In a ViewModel
FirestoreService.shared.listenToRide(rideId: id) { [weak self] ride in
    self?.currentRide = ride   // @Published triggers View re-render
}
```

1. ViewModel registers a Firestore `addSnapshotListener`.
2. Firestore pushes a new snapshot whenever the document changes.
3. ViewModel updates a `@Published` property.
4. SwiftUI View (subscribed via `@StateObject` / `@ObservedObject`) re-renders automatically.

## Where It's Used

| ViewModel | Listened data |
|-----------|--------------|
| `RideInProgressViewModel` | Active ride status |
| `DriverRequestsViewModel` | Incoming passenger requests |
| `MyRequestsViewModel` | Passenger's request status changes |
| `ActiveRideViewModel` | Real-time location / ride state |
| `PassengerRidesViewModel` | Available rides list |

## Lifecycle

Listeners must be **detached** when the ViewModel is deallocated to prevent memory leaks and ghost listeners. Typically done in `deinit` or `onDisappear`.

## Related

- [MVVM](MVVM.md) — `@Published` / `@StateObject` pattern
- [Firebase](Firebase.md) — Firestore as the event source
