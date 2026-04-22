---
title: MVVM Architecture
type: concept
tags: [architecture, swiftui, viewmodel]
related: [concepts/Firebase.md, concepts/ServiceLayer.md, concepts/RealtimeListeners.md]
source_count: 1
last_updated: 2026-04-22
---

# MVVM Architecture

UniRide follows strict MVVM. The four layers and their responsibilities:

```
View  →  ViewModel  →  Service  →  Cloud Function  →  Firestore
 UI       Logic       Backend        Server rules       Database
```

## Layers

### Model
Swift structs mirroring Firestore documents.
Files: `Ride.swift`, `RideRequest.swift`, `User.swift`, `RideHistory.swift`, `UserAnalytics.swift`, `WeatherData.swift`, `Ride+Urgency.swift`

### View
SwiftUI screens. No business logic — only display and user input forwarding.
Key files: `HomeView`, `RidesView`, `CreateRideView`, `RideDetailView`, `RideInProgressView`, `DriverRequestsView`, `ChatView`, `RecommendationsView`

### ViewModel
`@Observable` or `ObservableObject` classes. Own the state (`@Published`), call Services, expose data to Views.
Key files: `CreateRideViewModel`, `PassengerRidesViewModel`, `DriverRequestsViewModel`, `RideInProgressViewModel`, `ChatbotViewModel`, `RecommendationsViewModel`, `ActiveRideViewModel`

### Service
Singleton classes. All Firebase/API communication lives here. Never called from Views directly.
See [ServiceLayer](ServiceLayer.md).

## Reactive Bindings

| Tool | Where | Purpose |
|------|-------|---------|
| `@Published` | ViewModels | Broadcast property changes |
| `@StateObject` / `@ObservedObject` | Views | Subscribe to ViewModels |
| `@State` | Views | Local ephemeral state |

## Rule
> No business logic in Views. No Firebase calls in Views. Views only call ViewModel methods.
