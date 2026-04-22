---
title: AI Chatbot
type: feature
tags: [ai, gemini, chatbot, ux]
related: [features/AIRecommendations.md, concepts/ServiceLayer.md]
source_count: 1
last_updated: 2026-04-22
---

# AI Chatbot

Gemini-powered in-app assistant that answers questions about campus commuting.

## Views
`ChatView`

## ViewModel
`ChatbotViewModel`

## Behavior

- Context-aware: knows the user's current role (driver/passenger), active rides, and campus context.
- Answers questions like "When is the next ride to the engineering building?" or "How do I create a ride?"
- Does **not** replace the main app flows — it's an assistant overlay.

## Implementation

Messages are sent to a Cloud Function that formats a Gemini prompt with user context and returns a response. The client never calls the Gemini API directly.

## Related
- [AIRecommendations](AIRecommendations.md) — other Gemini-powered feature
