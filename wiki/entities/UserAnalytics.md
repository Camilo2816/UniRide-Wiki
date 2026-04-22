---
title: UserAnalytics
type: entity
tags: [model, firestore, ai, recommendations]
related: [entities/User.md, entities/RideHistory.md, features/AIRecommendations.md]
source_count: 1
last_updated: 2026-04-22
---

# UserAnalytics

Stores behavioral data per user, used as input for the Gemini AI recommendations engine.

## Firestore Path
`userAnalytics/{userId}`

## Purpose

Accumulates ride patterns (preferred routes, times, frequency) to power [AI ride recommendations](../features/AIRecommendations.md).

## Key Fields

| Field | Type | Notes |
|-------|------|-------|
| `userId` | String | |
| `rideHistory` | Array/Ref | Links to past rides |
| `preferredRoutes` | Array | Inferred from history |
| `peakUsageTimes` | Object | Time-of-day patterns |

## Update Rule

Updated by Cloud Functions atomically with [RideHistory](RideHistory.md) creation — never written by the client.

## Related

- [AIRecommendations feature](../features/AIRecommendations.md)
- [RecommendationsViewModel](../concepts/MVVM.md)
