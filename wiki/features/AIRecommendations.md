---
title: AI Ride Recommendations
type: feature
tags: [ai, gemini, recommendations, analytics]
related: [entities/UserAnalytics.md, concepts/ServiceLayer.md]
source_count: 1
last_updated: 2026-04-22
---

# AI Ride Recommendations

Gemini-powered system that suggests rides to passengers based on behavioral history.

## Views
`RecommendationsView`

## ViewModel
`RecommendationsViewModel`

## Data Flow

```
UserAnalytics (Firestore) → RecommendationsViewModel
  → CloudFunctionsService calls Gemini API (server-side)
  → Returns ranked list of suggested rides
  → RecommendationsView displays them
```

## Input Signals
- Past ride routes (`UserAnalytics.preferredRoutes`)
- Peak usage times (`UserAnalytics.peakUsageTimes`)
- Current available rides

## Why Server-Side
Gemini API calls go through Cloud Functions, not the iOS client. This keeps the API key secret and lets the backend apply rate limiting and caching.

## Related
- [UserAnalytics entity](../entities/UserAnalytics.md)
- [Chatbot feature](Chatbot.md) — same Gemini integration, different use case
