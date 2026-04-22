---
title: Weather-Aware Forecasting
type: feature
tags: [weather, openweathermap, demand, ux]
related: [entities/WeatherData.md, concepts/ServiceLayer.md]
source_count: 1
last_updated: 2026-04-22
---

# Weather-Aware Forecasting

Adjusts estimated wait times and ride demand signals based on current and forecast weather.

## Services Involved
- `OpenWeatherMapService` — fetches `WeatherData`
- `QueueEstimationService` — combines weather + historical demand to estimate wait time

## Logic

Rainy or extreme weather → higher demand → longer estimated wait times displayed to passengers.

## Where Displayed
- `RidesView` — wait time estimates next to available rides
- Potentially `RecommendationsView` — urgency scoring for recommended rides

## Data Source
OpenWeatherMap REST API. API key stored server-side (Cloud Functions env) or client `.env` — **never committed**.

## Related
- [WeatherData entity](../entities/WeatherData.md)
- [Ride+Urgency](../entities/Ride.md) — urgency scoring may incorporate weather
