---
title: WeatherData
type: entity
tags: [model, weather, openweathermap]
related: [features/WeatherForecasting.md, concepts/ServiceLayer.md]
source_count: 1
last_updated: 2026-04-22
---

# WeatherData

Model for weather information fetched from the OpenWeatherMap API. Used to adjust ride demand estimates and wait times.

## Source

Fetched by `OpenWeatherMapService` (client-side HTTP call to OpenWeatherMap API).

## Key Fields

| Field | Type | Notes |
|-------|------|-------|
| `temperature` | Double | °C or °F |
| `condition` | String | `"rain"`, `"clear"`, etc. |
| `humidity` | Int | % |
| `forecastHours` | Array | Hourly forecast window |

## Usage

`QueueEstimationService` reads `WeatherData` to adjust wait time predictions — rainy days increase demand.

## Related

- [WeatherForecasting feature](../features/WeatherForecasting.md)
- [QueueEstimationService](../concepts/ServiceLayer.md)
