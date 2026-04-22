---
title: Service Layer
type: concept
tags: [architecture, singleton, services]
related: [concepts/MVVM.md, concepts/Firebase.md]
source_count: 1
last_updated: 2026-04-22
---

# Service Layer

All backend communication is isolated in dedicated singleton service classes. ViewModels call services; Views never call services directly.

## Services

| Service | Singleton | Responsibility |
|---------|-----------|---------------|
| `AuthService` | `AuthService.shared` | Firebase Auth — login, logout, sign-up |
| `FirestoreService` | `FirestoreService.shared` | Firestore reads, writes, real-time listeners |
| `CloudFunctionsService` | `CloudFunctionsService.shared` | Invoke Firebase Cloud Functions |
| `OpenWeatherMapService` | — | Fetch weather data from OpenWeatherMap API |
| `LocationService` | — | CoreLocation — user's current GPS position |
| `LocationSearchService` | — | Address search / geocoding |
| `QueueEstimationService` | — | Estimate wait times (uses WeatherData) |
| `RideRankingService` | — | Rank/sort available rides for passenger |
| `UserSession` | `UserSession.shared` | Holds authenticated user state app-wide |
| `AppFacade` | — | Unified entry point (see AppFacadeType / AppFacadeModels) |

## Singleton Pattern

```swift
// Correct — ViewModel delegates to service
viewModel.requestRide() → CloudFunctionsService.shared.call("createRideRequest", ...)

// Wrong — View calls Firebase directly
FirebaseFirestore.firestore().collection("rides").addDocument(...)
```

## AppFacade

`AppFacade` + `AppFacadeType` + `AppFacadeModels` form a facade over multiple services, providing a single API surface for complex multi-service operations. Useful for testing (swap the facade implementation).

## Benefits

- Backend changes affect only service files, not ViewModels or Views.
- Centralized error handling per service.
- Prevents duplicate Firebase client instantiation.
