---
title: Source — ARCHITECTURE.md
type: source
tags: [architecture, mvvm, patterns, source]
related: [concepts/MVVM.md, concepts/ServiceLayer.md, concepts/RealtimeListeners.md]
last_updated: 2026-04-22
---

# Source: ARCHITECTURE.md

**Origin:** `ARCHITECTURE.md` in `MovilesGN01/GN1-Swift` repo root (develop branch)
**Ingested:** 2026-04-22

## Key Takeaways

1. **MVVM is the primary architectural style.** View → ViewModel → Service → Cloud Function → Firestore. No business logic bleeds into SwiftUI view bodies.

2. **Client–server separation is strict.** The app never writes to Firestore directly for important operations; all mutations go through Cloud Functions. This prevents client-side manipulation of seat counts and duplicate requests.

3. **Singleton pattern** is used for all services (`FirestoreService.shared`, `CloudFunctionsService.shared`, `AuthService.shared`, `UserSession.shared`). Prevents duplicate client instantiation.

4. **Observer/reactive pattern** via `@Published` + `@StateObject`/`@ObservedObject`. Real-time Firestore listeners push updates; SwiftUI re-renders automatically.

5. **Extensibility claim:** Adding a new feature requires only a new Model, ViewModel, and one or two Service calls. No structural changes needed.

## Wiki Pages Touched on Ingest
- Created: [MVVM](../concepts/MVVM.md), [Firebase](../concepts/Firebase.md), [ServiceLayer](../concepts/ServiceLayer.md), [RealtimeListeners](../concepts/RealtimeListeners.md)
- Created all entity pages, all feature pages, overview
